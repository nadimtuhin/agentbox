# AgentBox — prior art

Survey of existing open-source agent sandbox projects, checked December
2026. The question this answers: what already exists, what can AgentBox
reuse, and what is genuinely left to build? Facts below are from each
project's public repo/docs and the sources linked; licences and status
change fast in this space, so re-verify before depending on any of it.

## The field

| Project | Licence | Isolation | Self-hosting weight | What it is |
|---|---|---|---|---|
| [E2B](https://github.com/e2b-dev/E2B) | Apache-2.0 | Firecracker microVM per sandbox | Heavy: the full distributed system (API, orchestrator, template builder, Nomad/Consul, Postgres, Redis, …) via Terraform on GCP/AWS/Azure; a newer single-host "Embed" package exists but is labelled single-machine, not a production pattern | The reference hosted sandbox cloud; SDK-first (`Sandbox.create()`), pause/resume snapshots |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | Apache-2.0 | Delegated: gVisor or Kata via RuntimeClass (without one, a sandbox is just a pod) | Needs a Kubernetes cluster (1.25+) | SIG Apps `Sandbox` CRD + controller: stateful singleton pods, warm pools, claims. An orchestrator, not an isolation boundary |
| [microsandbox](https://github.com/superradcompany/microsandbox) | Apache-2.0 | libkrun microVM, own kernel, OCI images | Light: embeddable library + CLI, no daemon required; needs KVM (Linux) or Apple Silicon | Local-first microVM runtime; agents can spawn their own sandboxes via its MCP server; secrets kept outside the VM. Beta, breaking changes expected |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | MIT (enterprise tree PolyForm) | Docker container (recommended), process mode, or remote backends (E2B/Modal/Daytona plugins) | Medium: one Docker container for the app, runtime containers per conversation | A full coding-agent platform (its own agent + drives Claude Code/Codex/Gemini via ACP), web UI, CLI, SDK. AgentBox is not an agent; OpenHands is |
| [Coder](https://github.com/coder/coder) | AGPL-3.0 (enterprise dir separate) | Whatever the Terraform template builds: Docker, K8s pod, cloud VM | Medium-heavy: control plane + PostgreSQL + provisioners + templates | Self-hosted cloud dev environments for humans and agents; workspaces last hours/days, admin-managed templates. AGPL makes embedding it in a future commercial AgentBox a non-starter |
| [AIO Sandbox](https://github.com/agent-infra/sandbox) | Apache-2.0 | Single Docker container (quick start even runs `seccomp=unconfined`) | Light: one `docker run`; scheduling is left to you | All-in-one environment image: browser (VNC/CDP/MCP), shell, files, VS Code Server, Jupyter in one container, one filesystem. An image, not a control plane |
| [OpenSandbox](https://github.com/alibaba/OpenSandbox) | Apache-2.0 | Docker containers; gVisor/Kata/Firecracker options on K8s | Medium: a FastAPI server on Docker for single-node, Kubernetes for scale | Alibaba's general sandbox platform: unified lifecycle/execution OpenAPI specs, multi-language SDKs, CLI, MCP server, Docker→K8s runtimes |
| [CubeSandbox](https://github.com/TencentCloud/CubeSandbox) | Apache-2.0 (+ third-party exceptions) | RustVMM/KVM microVM per sandbox, eBPF network isolation | Medium-heavy: a cluster service on KVM hosts; one-click installer, Terraform targets Tencent Cloud | Tencent's self-hosted, E2B-SDK-compatible microVM service; sub-60ms cold starts, snapshot/clone, credential vault |
| [Anthropic Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) | Apache-2.0 | OS-level: Seatbelt (macOS), bubblewrap (Linux), no container | Light: `npx @anthropic-ai/sandbox-runtime <command>` | Filesystem/network restrictions for arbitrary processes and MCP servers; the runtime behind Claude Code's sandbox. Beta research preview. A wrapper, not an environment |
| Docker Sandboxes (`sbx`) | Proprietary (free local use) | microVM with own kernel + private Docker daemon | Light on a laptop; cloud sandboxes are Docker-managed | Docker's product for running coding agents locally (Claude Code, Codex, Cursor, …) with placeholder-credential proxying. Not open source, not a server you run |
| [Daytona](https://github.com/daytonaio/daytona) | Was Apache-2.0 | Docker containers (VM classes in hosted product) | — | Cautionary tale: the open-source repo is archived/unmaintained per December 2026 sources; the product continued as hosted/BYOC. Do not build on it |

### Name collision

"AgentBox" is taken, more than once. The most substantial is
[madarco/agentbox](https://github.com/madarco/agentbox) (MIT, created May
2026): a CLI that runs Claude Code / Codex / OpenCode in per-project
Docker boxes locally, with cloud providers (Hetzner, Daytona, Vercel, E2B,
DigitalOcean, remote Docker over SSH), checkpoints via `docker commit`,
and git credentials kept on the host via a relay. Smaller same-name
projects exist too (e.g. a per-project dev-container wrapper,
kevinveenbirkenbach/agentbox). Our AgentBox differs in shape — a
self-hosted service with a Box-by-Simular-compatible MCP API, a vault,
and a phone dashboard, rather than a laptop CLI — but the name overlap is
real and worth knowing before any public launch or company step; a rename
or a distinguishing qualifier may be needed then.

## What AgentBox can reuse

- **Sandbox engine**: plain Docker for phase 1 (simplest thing that
  works on one VM). When stronger isolation is wanted without a cluster,
  **microsandbox** (Apache-2.0, embeddable, OCI images) is the leading
  candidate to swap in behind the same box lifecycle; libkrun underneath
  it is also Apache-2.0.
- **Browser phase**: **AIO Sandbox**'s image is the reference for packing
  browser + shell + files + editor into one container with a shared
  filesystem; reuse its ideas (or the image) instead of assembling our
  own from parts.
- **In-box restrictions**: Anthropic's Sandbox Runtime could wrap agent
  commands inside a box for filesystem/network policy, if a second layer
  inside the container proves useful.
- **API shapes**: E2B/CubeSandbox show the value of SDK compatibility
  (CubeSandbox is literally "E2B, self-hosted, swap one URL") — the same
  play AgentBox makes against Box by Simular's MCP surface.

## What AgentBox must build itself

Honestly: the sandbox itself is a solved, crowded layer. None of the
projects above combines the specific shape AgentBox is for:

1. **Box-by-Simular-compatible MCP API** — same tool names and CLI verbs,
   so existing agent setups carry over by changing one server URL.
2. **Self-hosted on a single VM** — one small control service + Docker,
   run by one owner, no cluster, no distributed system, no tenant
   management.
3. **SSH-key push + repo clone workflow** — per-org keys in a vault,
   injected into a fresh box, repo cloned, results pushed back, box
   destroyed.
4. **Claude token vault with auto-login** — save the Claude Code login
   token once; every box starts already logged in; the injected copy
   dies with the box.
5. **Phone dashboard with login** — GitHub OAuth, live task/box/hardware
   visibility from a phone.

That combination — a stateless, self-hosted, Box-compatible computer for
coding agents, operable from a phone — is AgentBox's niche. The build is
the control service, vault, dashboard, and compatibility layer; the
isolation engine underneath should be borrowed, not reinvented.
