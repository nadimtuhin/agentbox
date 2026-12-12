# AgentBox

**AgentBox** is a stateless, Lambda-like computer for
coding agents. You send a task; AgentBox spins up a fresh cloud VM, clones the
repo the task needs, runs the agent (Claude Code, Codex, a test suite, …)
inside it, pushes the results back, and destroys the VM. Nothing is kept
between tasks. Your laptop can be off.

> **Status: planning.** Nothing is built yet. This repo holds the plan and
> the API design, and will hold the implementation as it lands.
> See [docs/PLAN.md](docs/PLAN.md) and [docs/API.md](docs/API.md).

## Why stateless?

Products like [Box by Simular](https://box.simular.ai) give your AI a
*persistent* cloud desktop: one machine per account, files and browser
logins kept between tasks, driven over one remote MCP server. That is the
right shape when the agent needs a signed-in browser and a desktop that
remembers.

AgentBox is the other shape, for coding work:

| | Persistent box | AgentBox |
|---|---|---|
| Machine | One long-lived desktop | Fresh VM per task |
| State | Files, logins, shell kept | None — clone in, push out, destroy |
| Billing fit | Monthly / always-on | Hourly / per-minute providers |
| Failure mode | A wedged box blocks everything | Kill the VM, start another |
| Trust | Shared logins live on the box | Per-task, per-org scoped tokens only |

Think AWS Lambda, but the function is a whole Linux VM and the payload is a
coding-agent task.

## How it works (planned)

AgentBox is **self-hosted first**: you run one small control service plus
Docker on your own VM. No management system, no tenants — it serves you.
Ephemeral cloud VMs per task come later, behind the same API.

1. A task arrives over MCP, the CLI, or the dashboard: "run the tests on
   repo X", "offload this Claude Code task", "fix issue #123 and open a
   PR". A task names the repo and branch to clone, the agent and prompt to
   run, and where results go.
2. A fresh Docker sandbox container starts on your VM (later: optionally a
   fresh cloud VM — TierHive, DigitalOcean, Vultr, …).
3. Your SSH key for that org and your saved Claude Code login token are
   injected from the secrets vault, the repo clones, and the agent starts
   already logged in. You push your SSH key and save your Claude token
   once; no per-run login. Secrets reach commands as stand-ins the AI
   never sees.
4. The agent runs. From your phone, you log in to the dashboard (GitHub
   OAuth) and watch it live: cloning, running, logs, cost, result links.
5. Results are pushed back (commits, a branch, a PR, test output), the
   container is destroyed, and the injected keys die with it.

## Compatibility

AgentBox deliberately mirrors the Box by Simular API surface — same MCP tool
names, same CLI verbs (`connect` / `doctor` / `remove`), same auth shapes
(OAuth or a personal key) — so existing agent setups and habits carry over
without rethinking. The differences are lifecycle semantics: there is no
persistent desktop to wake, hibernate, or save; a box exists for one task.
The full mapping is in [docs/PLAN.md](docs/PLAN.md#mcp-compatibility) and
the tool spec in [docs/API.md](docs/API.md).

## Docs

- [docs/PLAN.md](docs/PLAN.md) — goals, architecture, provider drivers,
  lifecycle, security, roadmap.
- [docs/API.md](docs/API.md) — the MCP tool surface and CLI spec.
- [docs/PRIOR-ART.md](docs/PRIOR-ART.md) — survey of existing open-source
  agent sandboxes: what to reuse, what to build, and the name collision.

## License

MIT (planned; license file lands with the first code).
