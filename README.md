# Baksho

**Baksho** (বাক্স, Bengali for "box") is a stateless, Lambda-like computer for
coding agents. You send a task; Baksho spins up a fresh cloud VM, clones the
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

Baksho is the other shape, for coding work:

| | Persistent box | Baksho |
|---|---|---|
| Machine | One long-lived desktop | Fresh VM per task |
| State | Files, logins, shell kept | None — clone in, push out, destroy |
| Billing fit | Monthly / always-on | Hourly / per-minute providers |
| Failure mode | A wedged box blocks everything | Kill the VM, start another |
| Trust | Shared logins live on the box | Per-task, per-org scoped tokens only |

Think AWS Lambda, but the function is a whole Linux VM and the payload is a
coding-agent task.

## How it works (planned)

1. A task arrives over MCP or the CLI: "run the tests on repo X", "offload
   this Claude Code task", "fix issue #123 and open a PR".
2. The orchestrator (a small Kubernetes-like control plane) picks a provider
   — TierHive, DigitalOcean, Vultr, … — and creates a fresh VM.
3. The VM bootstraps: agent CLIs installed, the one repo the task needs
   cloned with a least-privilege token for that org, secrets injected as
   stand-ins the AI never sees.
4. The agent runs. You can watch it live and take over.
5. Results are pushed back (commits, a branch, a PR, test output), the VM
   is destroyed, and the meter stops.

## Compatibility

Baksho deliberately mirrors the Box by Simular API surface — same MCP tool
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

## License

MIT (planned; license file lands with the first code).
