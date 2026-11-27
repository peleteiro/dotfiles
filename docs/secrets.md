# Secrets & 1Password

Everything that involves a private key — SSH authentication to remotes, git
commit signing — flows through 1Password. By default there is no local
`~/.ssh/id_*` private key, no GPG keyring, no `gpg-agent`. The 1Password app
holds the keys and answers signing/auth requests through its SSH agent socket.

A machine that must work without the 1Password agent (headless, remote
sessions, unattended jobs) can opt out with
[`ssh-key-sync`](#working-without-the-1password-agent-ssh-key-sync), which
copies the key from 1Password into `~/.ssh/`.

This document explains the moving parts and how to recover when something
breaks.

## Components

| Piece | Role | Installed by |
|-------|------|--------------|
| **1Password Desktop** | Hosts the SSH agent socket. Required for auth/signing to work. | `apply-install` (GUI environments only on Linux; always present on macOS) |
| **1Password CLI** (`op`) | Read items from the command line (`my-key`, scripts). | `apply-install` (always — works without GUI) |
| **`my-key`** | Fetches the SSH key (public or private) from 1Password via `op`. | Copied to `~/.bin/` by `apply-files`. See [`utilities.md`](./utilities.md#my-key--read-ssh-key-from-1password). |
| **`ssh-key-sync`** | Copies the SSH key from 1Password to `~/.ssh/id_ed25519` so the machine works without the agent. | Copied to `~/.bin/` by `apply-files`. See [below](#working-without-the-1password-agent-ssh-key-sync). |
| **SSH key (1Password item)** | Used for both SSH auth and git signing. Item ID exported as `OP_SSH_KEY_ID`. | Created manually in 1Password. |

## How the SSH agent integration works

1Password Desktop opens a Unix socket and listens for SSH-protocol messages.
Our shell config exports `SSH_AUTH_SOCK` pointing at that socket:

- **macOS:** `$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock`
- **Linux (with GUI):** `$HOME/.1password/agent.sock`

Set in:
- [`home/.shared_shell_config-macos`](../home/.shared_shell_config-macos)
- [`home/.shared_shell_config-linux`](../home/.shared_shell_config-linux)

When `ssh`, `git fetch`, or `ssh-keygen -Y sign` runs, OpenSSH talks to that
socket; 1Password pops a confirmation dialog; the operation completes.

## SSH authentication

By default there is **no** private key in `~/.ssh/`. The `~/.ssh/config`
references `IdentityAgent` (path replaced by `apply-files` at copy time to
handle the macOS Group Container with spaces), so OpenSSH goes through the
1Password agent — unless `ssh-key-sync` installed a local key file (next
section).

Verify it is working:

```bash
echo $SSH_AUTH_SOCK     # Should point at the 1Password socket
ssh-add -L              # Should list your public key(s) — no prompt
ssh -T git@github.com   # Should authenticate without password
```

## Working without the 1Password agent (`ssh-key-sync`)

```bash
ssh-key-sync            # copy the key from 1Password to ~/.ssh/id_ed25519(.pub)
ssh-key-sync --remove   # delete the local copy and go back to the agent
```

`ssh-key-sync` needs `op` signed in **once**, to read the item in
`OP_SSH_KEY_ID`. After that the machine no longer needs 1Password for SSH or
for commit signing. Run it again after rotating the key in 1Password: it
replaces the local copy and prints the old and new fingerprints.

The key file is the switch — nothing else has to be toggled:

| While `~/.ssh/id_ed25519` exists | Where |
|---|---|
| `ssh` uses the file and ignores the agent (`IdentityAgent none`, `IdentitiesOnly yes`) | `Match exec` block at the top of [`home/.ssh/config-*`](../home/.ssh/) |
| New shells stop exporting the 1Password socket as `SSH_AUTH_SOCK` | [`home/.shared_shell_config-*`](../home/) |
| git signs with the file: `user.signingkey = ~/.ssh/id_ed25519.pub`, `commit.gpgsign` / `tag.gpgsign` on | set by `ssh-key-sync`, re-applied by `apply-files` |

Open a new shell after running it: a shell that still has the 1Password socket
in `SSH_AUTH_SOCK` keeps signing through the agent.

Trade-off: the private key sits on disk **unencrypted** (mode `0600`), instead
of behind 1Password's approval prompt. Use it on machines where that is
acceptable. `--remove` deletes both files and points `user.signingkey` back at
the inline `key::` public key, so signing returns to the agent.

`ssh-key-sync` owns `~/.ssh/id_ed25519`: a different key already at that path
is replaced.

The [`ssh-keys` Ansible role](../ansible/README.md) does the same for remote
machines, reading the key on the controller.

## Git commit signing (SSH-based)

We use git's native SSH signing (no GPG, no `~/.gnupg/`).

### What is configured where

[`home/.gitconfig-base`](../home/.gitconfig-base):

```ini
[gpg]
  format = ssh
[user]
  signingkey = key::ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...
```

The `key::` prefix tells git to use the inline string as the public key
instead of reading from a file. The public key is, well, public — versioning
it in the repository is safe.

**`commit.gpgsign` is intentionally NOT set in `.gitconfig-base`.** Instead,
`apply-files` appends it to `~/.gitconfig` only when something can produce the
signature — the local key file from `ssh-key-sync`, or a reachable SSH agent:

```bash
if [ -f ~/.ssh/id_ed25519 ] && [ -f ~/.ssh/id_ed25519.pub ]; then
  # …append [user] signingkey = ~/.ssh/id_ed25519.pub, plus gpgsign = true
elif ssh-add -L > /dev/null 2>&1; then
  # …append [commit] gpgsign = true and [tag] gpgsign = true
fi
```

This means cloning the dotfiles on a headless server (no 1Password Desktop,
no local key) leaves `git commit` working — it just doesn't sign. On GUI
machines with 1Password running, signing is enabled automatically.

### Signing flow

1. `git commit` calls the SSH signing program (default: `ssh-keygen -Y sign`).
2. `ssh-keygen` uses the `key::` inline pubkey to identify which key to ask
   the agent for.
3. The agent (1Password) prompts for confirmation (TouchID / Watch / system
   auth), produces a signature, returns it to git.
4. Git embeds the signature in the commit object.

### Verifying signatures locally

You don't have an `allowed_signers` file by default, so `git log
--show-signature` will not be able to verify your own commits. To enable
verification, write a file like `~/.ssh/allowed_signers` with:

```
your-email@example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... (same key)
```

And configure:

```bash
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Not part of the base config because it duplicates the pubkey.

### Push the public key to GitHub

For GitHub to show commits as **Verified**, add the same SSH key under
**Settings → SSH and GPG keys**, and pick the **"Signing Key"** type
(not "Authentication Key" — you can add the same key twice with both roles).

## When things break

### SSH auth fails / "Could not open connection to your authentication agent"

```bash
echo $SSH_AUTH_SOCK         # empty? agent socket is not exported
ls -la "$SSH_AUTH_SOCK"     # missing? 1Password Desktop is not running
```

Open 1Password Desktop, enable **Settings → Developer → Use the SSH agent**.
Restart the shell.

### Commit signing fails

```bash
git config --global gpg.format          # → ssh
git config --global user.signingkey     # → key::ssh-ed25519 …
git config --global commit.gpgsign      # → true  (set by apply-files if agent OK)
ssh-add -L                              # → lists your key
```

If `ssh-add -L` shows the key but signing still fails, try the signing
operation directly:

```bash
echo test | ssh-keygen -Y sign -n git -f <(echo "ssh-ed25519 AAAAC3...")
```

The error message from `ssh-keygen` is usually more informative than git's
generic *"gpg failed to sign the data"*.

### `op` says you are not signed in

```bash
op account list             # → empty if not signed in
op signin                   # → interactive sign-in
```

After signing in, any script that uses `op` (like `my-key`, or the optional
commit-signing activation in `apply-files`) will work.

## Rotating the SSH key

1. Generate a new key in 1Password (let it manage the key material).
2. Update `OP_SSH_KEY_ID` in [`shared_shell_config-{macos,linux}`](../home/)
   if the item ID changed.
3. Replace the inline pubkey in [`.gitconfig-base`](../home/.gitconfig-base).
4. Run `./dotfiles apply:files`.
   On machines that use a local key file, also run `ssh-key-sync`.
5. Add the new pubkey to GitHub (both auth + signing roles) and any other
   remotes.
6. Remove the old key from GitHub once you have confirmed signing works.
