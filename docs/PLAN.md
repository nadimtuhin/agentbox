# AgentBox — plan

Status: planning. Nothing built yet. This document is the design we will
build against, in phases. It will be updated as decisions land.

## 1. Idea

A stateless, Lambda-like execution service for coding agents.

- A task is submitted over MCP or CLI.
- A fresh hourly VM is created on a cloud provider.
- The VM clones exactly the repo the task needs, runs the agent or command,
  pushes results back, and is destroyed.
- No state survives a task. The next task gets a clean machine.

Motivating setup: one person, several GitHub organizations (e.g. Kradle,
LotForce, Shikho) plus personal projects, a laptop that is often off, and
cloud accounts that bill by the hour or by token balance. Work should run
while the laptop sleeps, on a clean machine, for the price of the minutes
it actually takes.

Non-goals:

- A persistent desktop with kept browser logins (that is Box by Simular's
  shape; AgentBox is compatible with its API, not a clone of its product).
- General-purpose serverless functions (Lambda already exists).
- Multi-tenant SaaS on day one. Single operator first; the design should
  not preclude tenants later.

## 2. Architecture

A small Kubernetes-like control plane. The analogy is deliberate: tasks are
pods, VMs are nodes that exist for one pod, providers are node pools.

```
 agent app / CLI ──MCP / HTTPS──▶ control plane ──▶ provider driver ──▶ VM
 (Claude Code,                    │  task queue        TierHive          │
  Codex, Cursor,                  │  scheduler         DigitalOcean      │ bootstrap
  ChatGPT, …)                     │  lifecycle mgr     Vultr             │ clone repo
                                  │  secrets broker    Linveo (later)    │ run agent
                                  │  cost guardrails                     │ push results
                                  └◀── status / logs / live view ────────┘ destroy
```

Components:

- **Task queue** — durable list of submitted tasks with state
  (queued → provisioning → bootstrapping → running → collecting →
  done/failed), priority, and per-task limits (wall-clock TTL, provider,
  VM size, repo, org).
- **Scheduler** — picks a provider + size per task from policy: cheapest
  that fits, token-balance-aware (spend accumulated provider tokens first),
  region, and concurrency caps per provider and per org.
- **Provider drivers** — one per cloud, behind a narrow interface:
  `create(spec) → vm`, `destroy(vm)`, `status(vm)`, `list()`. Drivers hide
  each provider's billing model (see §4).
- **Lifecycle manager** — drives each VM through create → bootstrap →
  clone → run → collect → destroy, with timeouts at every step and a
  garbage collector that reaps orphaned VMs (the single most important
  cost-safety feature: a forgotten VM bills forever).
- **Secrets broker** — holds real secrets; VMs and agents only ever see
  stand-ins (see §6).
- **Live view** — stream logs/screen from the running VM; allow takeover
  (SSH or web terminal) for debugging a stuck task.

The control plane itself is small and stateful (queue + config); it can run
on any always-on tiny VM. Everything expensive is ephemeral.

## 3. Worker VM lifecycle

1. **Create** — fresh VM from a stock image (Ubuntu LTS), sized to the task.
2. **Bootstrap** — cloud-init / first-boot script: install agent CLIs
   (Claude Code, Codex, …), git, language toolchains the task declares,
   and the AgentBox worker agent. Target: ready in tens of seconds; a
   pre-baked snapshot per provider is a later optimization.
3. **Clone** — exactly one repo (the task's), with a least-privilege token
   scoped to that org/repo, injected at clone time and never written to
   disk in plaintext beyond the git credential helper's memory.
4. **Run** — the agent or command executes with the task's TTL. Output
   streams to the control plane. Secrets appear to commands as real values
   via the broker's stand-in substitution; the agent sees placeholders.
5. **Collect** — commits pushed to a task branch (never directly to a
   protected branch), PR opened if requested, test output / artifacts
   uploaded, hand-over note written.
6. **Destroy** — VM deleted, token revoked, meter stopped. Destroy happens
   on success, failure, timeout, and control-plane restart (GC sweep).

Guardrails: hard TTL per task, max concurrent VMs, max spend per day,
provider balance checks before provisioning, and an alert if any VM lives
past its TTL.

**Docker sandbox:** yes — inside each ephemeral VM, the task itself runs
in a Docker sandbox container, one container per task, destroyed with the
VM. The container is the execution engine: it pins the toolchain and agent
CLIs to a known image, keeps the task's filesystem and processes isolated
from the VM host, and makes bootstrap a `docker pull` instead of a long
install script. The VM around it provides the hard boundary (fresh kernel,
fresh disk, provider-level destroy) that a container alone cannot. If
tasks ever run untrusted code, the container can be swapped for a microVM
(Firecracker-style) as a later hardening option without changing the API
or the lifecycle above.

## 4. Providers

| Provider | Billing | Fit |
|---|---|---|
| TierHive | Token balance; tokens accumulate | Good — spend banked tokens on burst tasks |
| DigitalOcean | Hourly droplets, full API | Good — reference driver, predictable |
| Vultr | Hourly instances, API | Good |
| Linveo | Monthly credit, no hourly | Poor fit for ephemeral; maybe a standing control-plane host |

MVP picks **one** provider (DigitalOcean for API maturity, or TierHive to
burn token balance) and proves the lifecycle end to end. Drivers for the
rest follow behind the same interface; the scheduler then arbitrages price
and balance across them.

## 5. MCP compatibility

AgentBox mirrors the Box by Simular tool surface so agents and users do not
relearn anything. Same names wherever the semantics survive; lifecycle
tools are reinterpreted for ephemeral boxes (full spec in
[API.md](API.md)).

| Box by Simular tool | AgentBox | Notes |
|---|---|---|
| `shell` | `shell` | Runs in the task VM; a shell call with no live task provisions one |
| `read_file` / `write_file` / `edit_file` / `list_dir` | same | Paths are inside the task VM's workspace |
| `browser_navigate` / `browser_snapshot` / `browser_click` / `browser_type` / `browser_fill` / `browser_read` / `browser_fetch` / `browser_tabs` | same, phase 2 | Headless Chrome in the VM; no kept logins between tasks |
| `screenshot` / `computer_state` / `computer_act` | same, phase 3 | Needs a desktop image; opt-in per task |
| `gui_plan` / `script_run` / `desk` | same, phase 3 | With the desktop phase |
| `box_status` | `box_status` | Status of the current task's VM (or none) |
| `box_list` | `box_list` | Lists live task VMs instead of account boxes |
| `box_wake` | `box_wake` | Provisions a fresh VM (there is nothing asleep to wake) |
| `box_hibernate` | `box_hibernate` | Collects results and destroys the VM early |
| `box_save` | `box_save` | Pushes workspace state to the task branch, then destroys |

Transport and auth also mirror theirs: one remote MCP server over
streamable HTTP, OAuth sign-in, or a personal key for clients that can only
send a fixed header. CLI verbs mirror theirs too: `connect` (auto-detect
Claude Code / Codex / Cursor / OpenCode / Hermes / OpenClaw / VS Code and
install), `doctor`, `remove` — plus AgentBox-specific `run` for submitting a
task directly.

Offload workflow, same as theirs: move a coding task from your machine
into a box, bring commits and a hand-over note back. In AgentBox the box is
created for the offload and destroyed after the hand-back.

## 6. Secrets

Same stand-in pattern as Box by Simular's secrets page:

- Real keys live in the control plane's secrets store, never in the repo,
  never in the task payload.
- The agent sees placeholders (e.g. `$AGENTBOX_SECRET_GITHUB_TOKEN_KRADLE`).
- At command execution time inside the VM, the worker substitutes real
  values for the subprocess environment only.
- Per-org GitHub tokens, least privilege: a Kradle task never receives a
  LotForce token. Tokens are short-lived where the provider allows, and
  revoked at destroy.

## 7. Security notes

- **Prompt injection**: the agent runs untrusted repo content and web
  pages. Isolation is the VM boundary plus scoped tokens; a compromised
  task can only reach its own repo and its own TTL.
- **Egress**: default-deny outbound except package registries, GitHub, and
  the model APIs the task declares. Relax per task, explicitly.
- **No shared logins**: nothing persistent to steal. Browser state dies
  with the VM.
- **Audit**: every task logs who submitted it, which repo/org, provider,
  VM id, cost, and what was pushed. Logs outlive the VM.
- **Cost attacks**: TTLs, concurrency caps, daily spend cap, orphan GC.

## 8. Roadmap

- **Phase 0 (now)** — this plan, API spec, repo.
- **Phase 1 (MVP)** — one provider driver, control plane with queue +
  lifecycle + GC, shell/file MCP tools, CLI `run`/`connect`/`doctor`/
  `remove`, offload workflow, per-org tokens, secrets stand-ins.
  Success test: from a phone, submit "run tests on repo X"; a VM appears,
  tests run, output returns, VM is gone, cost is minutes.
- **Phase 2** — browser tools (headless Chrome), second provider driver,
  scheduler price/balance policy, live log view.
- **Phase 3** — desktop image + screenshot/computer/gui tools, takeover.
- **Phase 4** — multi-provider scheduling polish, pre-baked snapshots for
  fast bootstrap, per-org concurrency and budgets, optional multi-tenancy.

## 9. Open questions

- Control plane language/runtime (Go for a single static binary? TypeScript
  for MCP ecosystem speed?).
- How the worker inside the VM talks back: long-poll, websocket, or the
  control plane SSHing in?
- Snapshot strategy per provider vs pure cloud-init bootstrap time.
- Model API keys: operator's keys via secrets broker, or per-task keys?
- Pricing display: show estimated cost before a task runs?
