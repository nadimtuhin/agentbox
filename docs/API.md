# AgentBox — API spec

Status: draft spec, nothing implemented yet. The surface deliberately
mirrors Box by Simular's MCP server so existing clients, prompts, and
habits carry over. Differences are lifecycle semantics only: an AgentBox box
is ephemeral, created for a task and destroyed after it.

## Server

- One remote MCP server, name `agentbox`, streamable HTTP transport
  (JSON-RPC, SSE streaming for long calls), same shape as
  `https://mcp.box.simular.ai/mcp`. Self-hosted endpoint; the operator
  runs the control service on their own VM.
- A local stdio adapter for clients that only speak stdio, installed by
  the CLI (see below).

## Auth

- **Dashboard login**: GitHub OAuth. The owner logs in from any browser
  (phone included) to watch tasks live; the same GitHub grant can cover
  repo access for cloning. Single owner in phase 1 — the login keeps the
  dashboard and API private, it does not manage tenants.
- **OAuth 2.0** sign-in on first MCP connect (MCP authorization): the
  client opens a browser page; the owner approves which orgs/repos the
  client may submit tasks for, and for how long. Revocable per client.
- **Personal key** for API / CLI / MCP clients that can only send a fixed
  header: a `ab_...` bearer token (theirs is `cb_...`), created in the
  dashboard, scoped per org, revocable.
- Secrets for tasks are separate from client auth: SSH keys and agent
  login tokens live in the vault (see
  [PLAN.md](PLAN.md#6-secrets-vault-ssh-keys-and-agent-logins)). Agents
  see stand-ins, never real keys.

## Concepts

- **Task** — one unit of work: repo + org and branch to clone, agent +
  prompt/session to run (or a plain command), TTL, box size, provider
  policy, and a result target (task branch, PR, artifacts, hand-over
  note). Submitted via MCP tools, CLI, or dashboard.
- **Box** — the ephemeral VM running a task. At most one box per task.
  Tools that need a machine act on the current session's box, provisioning
  one on first use (implicit task) if none exists.
- **Workspace** — the cloned repo inside the box. The only thing that
  leaves the box is what gets pushed: commits to a task branch, a PR,
  artifacts, and a hand-over note.

## Tools

### Shell and files (phase 1)

| Tool | Purpose | Input sketch | Output sketch |
|---|---|---|---|
| `shell` | Run a command in the box's persistent shell | `{command, timeout_s?}` | `{stdout, stderr, exit_code}` |
| `read_file` | Read a workspace file | `{path}` | `{content}` |
| `write_file` | Write a workspace file | `{path, content}` | `{ok}` |
| `edit_file` | Patch a workspace file | `{path, old, new}` | `{ok}` |
| `list_dir` | List a workspace directory | `{path}` | `{entries[]}` |

First `shell`/`read_file` call in a session with no box provisions one
(default size/provider policy, no repo unless the session declared one).

### Browser (phase 2)

Headless Chrome inside the box; no logins persist between tasks.

| Tool | Purpose |
|---|---|
| `browser_navigate` | Open a URL |
| `browser_snapshot` | Accessibility snapshot with element refs |
| `browser_click` | Click an element ref |
| `browser_type` | Type into an element ref |
| `browser_fill` | Fill a form field |
| `browser_read` | Read page text |
| `browser_fetch` | Fetch a URL from inside the box (egress policy applies) |
| `browser_tabs` | List/open/close tabs |

### Desktop (phase 3, opt-in desktop image)

| Tool | Purpose |
|---|---|
| `screenshot` | Capture the desktop |
| `computer_state` | Windows + accessibility elements |
| `computer_act` | Raw pointer/keyboard action |
| `gui_plan` | Multi-step GUI plan in one call |
| `script_run` | Script the desktop |
| `desk` | Single accessibility-tree action |

### Machine / lifecycle

Same names as Box by Simular, ephemeral semantics:

| Tool | AgentBox semantics |
|---|---|
| `box_status` | Current box: task, provider, VM id, uptime, TTL remaining, estimated cost so far; or "no box" |
| `box_list` | All live boxes (running tasks) for the operator |
| `box_wake` | Provision a fresh box now (optionally with repo/org/size); returns when bootstrap completes |
| `box_hibernate` | Finish early: collect results, push, destroy the VM |
| `box_save` | Push workspace state to the task branch and destroy (there is no snapshot to resume; resume = new box + clone the branch) |

### Task submission (AgentBox addition)

Box by Simular has no task concept (the desktop is the state), so these
are new, kept minimal:

| Tool | Purpose | Input sketch |
|---|---|---|
| `task_submit` | Submit a coding task | `{repo, org, branch?, instruction, agent?, ttl_s?, size?, provider?, result?: {push_branch?, open_pr?, artifacts?}}` → `{task_id}` |
| `task_status` | Poll a task | `{task_id}` → `{state, box?, cost_estimate}` |
| `task_result` | Collect outcome | `{task_id}` → `{branch?, pr_url?, artifacts?, output, handover}` |
| `task_cancel` | Cancel + destroy | `{task_id}` |

## Dashboard and HTTP API

The dashboard is a small mobile-friendly web UI over the same task
records, behind the GitHub OAuth login. Sketch of its endpoints (all
require the login session or an `ab_...` key):

| Endpoint | Purpose |
|---|---|
| `GET /` | Dashboard: live tasks (cloning / agent running / done), logs, elapsed time, estimated cost, result links |
| `GET /auth/github` → `GET /auth/callback` | GitHub OAuth login |
| `GET /api/tasks` | List tasks with state (same records as `task_status`) |
| `POST /api/tasks` | Submit a task (same payload as `task_submit`) |
| `GET /api/tasks/:id/logs` | Streaming log tail (SSE) |
| `POST /api/tasks/:id/cancel` | Cancel + destroy |
| `PUT /api/vault/ssh-keys/:org` | Push/replace the SSH key for an org |
| `PUT /api/vault/agent-tokens/:agent` | Save an agent login token (e.g. Claude Code setup-token) |
| `POST /api/keys` | Create a personal `ab_...` key |

Optional completion notifications: a webhook URL (or push) fired on task
done/failed, configured in the dashboard.

## CLI

Mirrors `npx @simular-ai/box`:

```
npx agentbox connect    # detect Claude Code/Codex/Cursor/OpenCode/Hermes/
                      # OpenClaw/VS Code, install the MCP server into each
npx agentbox doctor     # check setup in each client + control service reachability
npx agentbox remove     # undo connect
npx agentbox run --repo <org/repo> --branch <branch> --agent claude-code "<instruction>"
npx agentbox ls         # live boxes and recent tasks with cost
npx agentbox logs <task_id>
npx agentbox key push --org <org> ~/.ssh/id_ed25519   # SSH key into the vault
npx agentbox token set claude-code                    # save Claude login token once
```

`connect` flags mirror theirs (`--client <ids>`, `--auth key` for clients
that need a personal key instead of OAuth).

## Offload workflow

Same as Box by Simular's offload: from a local coding agent, move the
current task into a box; the box clones the repo at the current branch,
continues the work, pushes commits, and returns a hand-over note. AgentBox
difference: the box is created for the offload and destroyed after the
hand-back; continuing later means a new box cloning the pushed branch.

## Errors and limits

- Provisioning failure (provider balance, quota): tool error naming the
  provider and reason; scheduler may retry on another provider per policy.
- TTL expiry: box is collected (best-effort push) and destroyed; result
  state `timeout` with partial output.
- Cost guardrails (concurrency, daily spend) reject `task_submit` /
  `box_wake` with a clear error rather than queueing silently.
