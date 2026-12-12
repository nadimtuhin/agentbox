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
- A heavy management system or multi-tenant control plane, initially.
  **Decided: self-hosted first.** Each user runs AgentBox on their own VM
  — one small control service plus Docker — and it serves that one owner.
  A hosted, multi-tenant version comes later only if the project grows
  into needing one; the design should not preclude it, but nothing in
  phase 1 is built for tenants.

## 2. Architecture

Self-hosted, single-node first: the owner runs one small control service
plus Docker on their own VM, and tasks execute as Docker sandbox
containers on that same VM. No fleet, no tenant management, no separate
management system to operate. The same control service can later schedule
tasks onto ephemeral cloud VMs (phase 2+) without changing the API — the
Kubernetes-like shape below is where it grows, not where it starts. The
analogy is deliberate: tasks are pods, boxes are nodes that exist for one
pod, providers are node pools.

```
 agent app / CLI ──MCP / HTTPS──▶ control service ─▶ provider driver ──▶ VM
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
- **Secrets vault / broker** — holds the owner's SSH keys, agent login
  tokens, and API keys; boxes and agents only ever see stand-ins, and real
  values are injected into a fresh container at start (see §6).
- **Dashboard** — a small, mobile-friendly web UI behind a login, so the
  owner can watch tasks from their phone (see §7).
- **Live view** — stream logs/screen from the running box; allow takeover
  (SSH or web terminal) for debugging a stuck task.

In phase 1 all of this is one service on the owner's VM, and the "provider
driver" is just local Docker. Everything expensive is still ephemeral:
containers are created per task and destroyed after it.

## 3. Box lifecycle

A box is one task's execution environment: in phase 1 a Docker sandbox
container on the owner's VM; from phase 2, optionally a fresh cloud VM
with the same container inside it. Either way the lifecycle is identical:

1. **Create** — fresh container (phase 1) or fresh VM from a stock image
   (phase 2+), sized to the task.
2. **Bootstrap** — start from the AgentBox image: agent CLIs (Claude Code,
   Codex, …), git, and the language toolchains the task declares are
   already in it, so ready means `docker pull` at most. Target: ready in
   tens of seconds.
3. **Inject credentials** — the owner's SSH key for the task's org and the
   agent's login token (e.g. Claude Code) are injected from the vault
   into the fresh container (see §6). Never baked into images.
4. **Clone** — exactly one repo (the task's), at the task's branch, using
   the injected SSH key or a least-privilege token scoped to that
   org/repo.
5. **Run** — the agent session or command executes with the task's TTL,
   already logged in. Output streams to the control service and the
   dashboard. Secrets appear to commands as real values via the broker's
   stand-in substitution; the agent sees placeholders.
6. **Collect** — commits pushed to a task branch (never directly to a
   protected branch), PR opened if requested, test output / artifacts
   uploaded, hand-over note written.
7. **Destroy** — container (and VM, if any) deleted, injected keys and
   tokens die with it, meter stopped. Destroy happens on success,
   failure, timeout, and control-service restart (GC sweep).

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

Phase 1 needs no provider at all: boxes are Docker containers on the
owner's own VM. When ephemeral cloud VMs arrive (phase 2), pick **one**
provider first (DigitalOcean for API maturity, or TierHive to burn token
balance) and prove the lifecycle end to end. Drivers for the rest follow
behind the same interface; the scheduler then arbitrages price and balance
across them.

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

## 6. Secrets vault: SSH keys and agent logins

Same stand-in pattern as Box by Simular's secrets page, plus the two
credentials a coding box cannot work without. All of this is decided
design, not open questions:

- **SSH key push.** The owner pushes an SSH key into AgentBox (via CLI,
  dashboard, or API) so boxes can clone private repos. The key lives in
  the vault, is injected into the fresh container at start, is never
  baked into an image, and is destroyed with the container. Per-org keys
  are supported — one key (or token) each for Kradle, LotForce, Shikho,
  and personal projects — and a task only ever receives its own org's
  credential: a Kradle task never sees a LotForce key.
- **Claude login, once.** The owner saves their Claude Code auth token
  (setup-token style, long-lived) in the vault once. Every run injects it
  into the fresh container, so Claude Code starts already logged in — no
  per-run manual login, ever. The injected copy dies with the container;
  the vault copy persists for the next run. The same pattern covers other
  agent CLIs (Codex, …) and plain API keys.
- Real secrets live in the vault, never in the repo, never in the task
  payload.
- The agent sees placeholders (e.g. `$AGENTBOX_SECRET_GITHUB_TOKEN_KRADLE`).
- At command execution time inside the box, the worker substitutes real
  values for the subprocess environment only.
- Least privilege throughout: tokens are short-lived where the provider
  allows, and revoked at destroy.

## 7. Dashboard and login

The owner must be able to see what is running from their phone, so
AgentBox ships a small web dashboard with a login system from phase 1:

- **Login**: GitHub OAuth — the natural fit, since the same grant can
  cover repo access for cloning — plus the personal key `ab_...` for
  API / CLI / MCP clients that cannot do OAuth. Single owner in phase 1;
  the login exists to keep the dashboard and API private, not to manage
  tenants.
- **Live task view** (mobile-friendly): every task with its state — which
  repo is cloning, whether the Claude (or other agent) session is
  running, progress and streaming logs, elapsed time and estimated cost,
  and result links (branch, PR, artifacts) when done.
- **Hardware visibility**: what is actually running on the machine right
  now — the live list of boxes/tasks, per-box CPU / memory / disk usage,
  host metrics (total CPU, memory, disk, load), and streaming logs per
  box. The owner should never need to SSH in just to answer "what is my
  VM doing?".
- **Notifications**: optional webhook / push on task completion or
  failure, so the owner does not have to keep the dashboard open.

## 8. Task definition

A task is a complete, self-contained unit of work:

- **Repo** to clone (org + name) and **branch** to start from.
- **Agent + instruction**: which agent CLI runs (Claude Code, Codex, …)
  and the prompt/session to run, or a plain command (e.g. a test suite).
- **Limits**: TTL, box size, provider policy.
- **Result target**: where results go — push a task branch, open a PR,
  upload artifacts, write a hand-over note.

This is exactly the `task_submit` / `task_status` / `task_result` /
`task_cancel` surface in [API.md](API.md); the dashboard is a view over
the same task records.

## 9. Security notes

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

## 10. Prior art (summary)

Full survey in [PRIOR-ART.md](PRIOR-ART.md). Short version: the sandbox
layer is crowded and mostly Apache-2.0 — E2B (Firecracker microVMs, heavy
distributed self-host), Kubernetes agent-sandbox (needs a cluster),
microsandbox (embeddable libkrun microVM library), OpenHands (MIT, a full
agent platform), Coder (AGPL-3.0 workspaces), AIO Sandbox (browser +
terminal + editor in one Docker container), OpenSandbox (Alibaba,
Docker→K8s sandbox API), CubeSandbox (Tencent, E2B-compatible microVMs),
Anthropic's Sandbox Runtime (OS-level wrapper), Docker Sandboxes
(proprietary, laptop-first), and Daytona (open-source repo archived —
do not build on it). The name "AgentBox" also already exists
(madarco/agentbox, a laptop CLI for agent Docker boxes) — a collision to
resolve before any public launch.

Reuse, don't reinvent: Docker as the phase-1 engine, microsandbox as the
stronger-isolation candidate, AIO Sandbox's image ideas for the browser
phase. Build ourselves: the combination none of them has —
Box-by-Simular-compatible MCP API + self-hosted single VM + SSH-key
push/repo clone + Claude token vault auto-login + phone dashboard with
login. That combination is AgentBox's niche.

## 11. Roadmap

- **Phase 0 (now)** — this plan, API spec, repo.
- **Phase 1 (MVP, self-hosted single-node)** — one control service +
  Docker on the owner's own VM: task queue + lifecycle + GC, Docker
  sandbox boxes, secrets vault (SSH key push, Claude token, per-org
  credentials), dashboard with GitHub OAuth login and live task view,
  shell/file MCP tools, CLI `run`/`connect`/`doctor`/`remove`, offload
  workflow. No cloud provider, no tenants, no management system.
  Success test: from a phone, log in and submit "run tests on repo X";
  a container appears, the repo clones, tests run, output returns,
  container is gone.
- **Phase 2** — ephemeral cloud VM boxes behind the same API (first
  provider driver), browser tools (headless Chrome), scheduler
  price/balance policy, completion notifications.
- **Phase 3** — desktop image + screenshot/computer/gui tools, takeover,
  second provider driver.
- **Phase 4** — multi-provider scheduling polish, pre-baked snapshots for
  fast bootstrap, per-org concurrency and budgets, and — only if it
  grows — a hosted multi-tenant version.

## 12. Open questions

- Control service language/runtime (Go for a single static binary?
  TypeScript for MCP ecosystem speed?).
- How the worker inside a cloud VM (phase 2+) talks back: long-poll,
  websocket, or the control service SSHing in?
- Snapshot strategy per provider vs pure cloud-init bootstrap time.
- Pricing display: show estimated cost before a task runs?
