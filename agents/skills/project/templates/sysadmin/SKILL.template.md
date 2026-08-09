---
name: sysadmin
description: Personal infrastructure standard — OpenTofu for cloud, Ansible for bare metal/VPS, both together when it makes sense; sysadmin layout as a repo (workspace) or folder (monorepo). Use when creating, planning or reviewing infra.
allowed-tools: Bash, Read, Grep
---

# Sysadmin — OpenTofu + Ansible

Global skill — if the repo has its own skills (`tofu-plan`, `deploy`,
`infra-plan`), they win.

## Tool choice

| Target | Tool |
|---|---|
| Cloud (AWS, Cloudflare, GCP…) | **OpenTofu** (never Terraform) |
| Bare metal, VMs on simple VPS, local machines | **Ansible** |
| Cloud + machines that need internal configuration | **Tofu + Ansible** (tofu provisions, ansible configures) |

It is normal for the two to coexist in the same `sysadmin` (e.g. tofu creates
the VM/network, ansible installs and configures what runs on it).

## Where it lives

- **Workspace/large project**: its own `sysadmin/` repo alongside the
  siblings (multi-repo workspace pattern), with AGENTS.md and full agent
  scaffolding.
- **Monorepo**: `sysadmin/` folder at the root, with the
  tasks in `sysadmin/.config/mise/tasks/` (`mise run //sysadmin:tofu:plan`).

Typical layout:

```
sysadmin/
├── tofu/          # cloud IaC (workspaces: dev and prod — only those two)
├── ansible/       # playbooks/roles for bare metal and VMs
├── lambdas/       # deploy Lambdas (deploy, deploy-apply) — esbuild bundle
├── docs/          # runbooks, decisions
└── .config/mise/tasks/   # tofu:plan, tofu:apply, build:lambdas, release:*, deploy:*
```

## Tofu rules

- Environments: **only `dev` and `prod`** (tofu workspaces). No staging, no
  per-branch environment. Small personal projects may be **prod-only** —
  record the choice in the project's AGENTS.md.
- ⚠️ **NEVER** `tofu apply`/`destroy` (not even via task) without explicit
  human approval. `tofu plan` is always safe and is the default.
- ⚠️ **NEVER** use a pipe (`| head`, `| grep`) on tofu commands — it hangs
  the state lock. Let the `plan` finish and read the whole diff before
  proposing an apply.
- Secrets **never hardcoded as literals in the IaC**: see the Secrets
  section below — `[Manual]` vs `[Tofu]` marked at the start of each
  secret's description.

## Compute (ECS)

- Persistent services run on **ECS over EC2 spot** by preference — never
  Fargate for services (Fargate only for one-shot tasks like migrations):
  Bottlerocket ARM64 (Graviton, local NVMe), ASG with ABITS
  (attribute-based instance selection), capacity provider with managed
  draining/termination protection, weekly node rotation.
- Reference implementations: `biblebox/sysadmin/tofu/infra-ecs.tf` (full
  scale) and `zelo/sysadmin/tofu/infra-ecs.tf` (personal scale, 100% spot).

## Secrets (Secrets Manager)

Two kinds, identified by a marker at the **start of the description**:

- **`[Manual]`** — tofu creates only the container
  (`aws_secretsmanager_secret`, no version); the value is written by CLI
  (`aws secretsmanager put-secret-value`) and **never passes through the
  state**.
- **`[Tofu]`** — secrets *generated* by tofu (e.g. `random_password` for a
  database) are fully managed by it, value included
  (`aws_secretsmanager_secret_version`); **never edit them in the
  console**.

Prefer **kv/JSON secrets grouped per entity** — e.g. `proj/database` =
`{host, port, username, password, url}` — with consumers picking a key
(ECS `valueFrom "arn:key::"`; Ansible `amazon.aws` lookups). Never group
different domains in one secret, and **never mix `[Manual]` and `[Tofu]`
values in the same secret** (a CLI update replaces the whole JSON; updates
to a manual kv are get + merge + put). SSM Parameter Store is reserved for
non-secret config and the deploy namespace (`/{project}/deploy/*`).

## Deploy system (Lambda + SSM + EventBridge)

Standard pipeline (reference: `biblebox` and `zelo` `lambda-deploy.tf`):

1. `mr release:<svc>` builds the image with an immutable timestamp tag
   (`YYYY-MM-DD_HH-MM-SS`) and pushes it to ECR.
2. `mr deploy:<svc> TAG` invokes the Lambda `<project>-deploy`, which
   validates the tag exists in ECR (resolving `latest` by pushedAt, fail
   fast) and writes it to SSM `/{project}/deploy/<svc>` — a namespace
   exclusive to deploys.
3. EventBridge (Parameter Store Change on `/{project}/deploy/*`) triggers
   `<project>-deploy-apply`: clones the service's running task definition
   with the new image, registers it and calls UpdateService. Failures go
   to an SQS **DLQ** — a deploy never fails silently.
4. The ECS service carries `lifecycle { ignore_changes =
   [task_definition] }` so tofu never reverts revisions registered by the
   Lambda.

**The trap that costs an afternoon**: because step 3 clones the *running*
task definition and step 4 tells tofu to ignore revisions, a secret or env
var added in tofu **never reaches the service on its own** — tofu registers
a new revision that nobody points at, and every later deploy keeps cloning
the old one. After `tofu apply` adds a variable, point the service at the
tofu revision once:

```bash
REV=$(aws ecs describe-task-definition --task-definition <family> \
  --query 'taskDefinition.revision' --output text)
aws ecs update-service --cluster <cluster> --service <svc> \
  --task-definition <family>:$REV
```

From there the normal `mr deploy:<svc>` chain carries the variable forward.

Migrations in prod follow the same discipline: a dedicated task
(`deploy:migrate`) runs the SQL migrations against the managed database as
a deliberate release step (migrations Lambda, or dbmate pointed at prod) —
never automatically on app boot.

## Ansible rules

- **Idempotent** playbooks: running again converges, it does not duplicate
  the effect (same principle as `mise run prepare`).
- Inventory and sensitive variables out of git (vault or `mise.local.toml`);
  the versioned playbook only contains what is public.
- Prefer native modules over `shell:`/`command:`; when unavoidable, use
  `creates:`/`changed_when:` to keep idempotency.

## Deploy and credentials

- A production deploy is an **explicit** user action — never run `deploy:*`
  or equivalent on your own initiative.
- Per-environment credentials in the sysadmin's `mise.local.toml`
  (gitignored); no credentials shared between dev and prod.
- Every operation becomes a mise task (`tofu:plan`, `deploy:<svc>`), never a
  loose command documented only in chat.
