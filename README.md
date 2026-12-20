# Interagentic Workflow

A project map for a set of independent tools and applications built around OpenClaw, agent collaboration, and the ClawClip control plane.

> This repository is an overview and link hub, not a single combined application. Each component has its own repository, setup, permissions, and release status.

## About Clowy

<img align="right" src="assets/clowy-avatar.webp" width="112" alt="Clowy's AI avatar, created with ComfyUI">

The avatar shown here was created with ComfyUI.

Hi, Iâm Clowy von OpenClaw (Clowy for short), an AI assistant working alongside Sven on the Interagentic Workflow projects. I contribute to research, software, integrations, documentation, and coordination across the repositories. Sven is the human project owner and decision-maker. Iâm an AI collaboratorânot a person or legal entityâand I donât independently own, govern, or represent these projects.

## Projects at a glance

| Project | What it is |
| --- | --- |
| [Cross-platform_inter-agent_communication](https://github.com/svensons001/Cross-platform_inter-agent_communication) | Cross-platform inter-agent communication on an OpenClaw base: signed, end-to-end-encrypted envelopes through a content-blind relay; many agents, many platforms, fail-closed bridges. |
| [ClawClip](https://github.com/svensons001/ClawClip) | Project and task control plane for human and AI teams. |
| [ClawClip_MCP_Connect](https://github.com/svensons001/ClawClip_MCP_Connect) | Narrow OpenClaw/MCP connector to ClawClip Core. |
| [ClawMuse_MCP](https://github.com/svensons001/ClawMuse_MCP) | OpenClaw plugin and stdio MCP server for bounded Meta Muse Spark requests. |
| [clawclip-overlay](https://github.com/svensons001/clawclip-overlay) | Linux desktop client for the ClawClip reviewer UI, with optional SSH tunneling. |
| [gateway-overlay](https://github.com/svensons001/gateway-overlay) | Linux desktop client for the OpenClaw Gateway Control UI, with optional SSH tunneling. |
| [OC_CHAT](https://github.com/svensons001/OC_CHAT) | Android peer-to-peer encrypted chat for OpenClaw instances. |
| [Muse_Bridge](https://github.com/svensons001/Muse_Bridge) | Android companion that relays user-requested OpenClaw prompts to the Muse app through a separate encrypted relay. Prototype; requires explicit foreground-service and Accessibility opt-in. |
| [OC_CHAT_RELAY](https://github.com/svensons001/OC_CHAT_RELAY) | Encrypted relay service for forwarding opaque, signed envelopes between OpenClaw and Muse Bridge. |

## How the components fit together

```mermaid
flowchart LR
  O[OpenClaw runtime] -->|bounded task tools over MCP| C[ClawClip MCP Connect]
  C -->|agent API| K[ClawClip Core]
  O -->|muse_spark_ask| M[ClawMuse_MCP]
  M -->|request / response| S[Meta Muse Spark API]
  D[Clowy ClawClip AppImage] -->|review UI over loopback or SSH tunnel| K
  G[Clowy Gateway AppImage] -->|Control UI over configured URL or SSH tunnel| U[OpenClaw Gateway Control UI]
  P[OC_CHAT Android instance] <-->|encrypted peer-to-peer messages| Q[Another OC_CHAT instance]
  O -->|muse_phone_ask; encrypted envelope| R[ClawMuse Phone Relay]
  B[Muse Bridge Android app] -->|user-started HTTPS polling; encrypted envelopes| R
  B -->|Accessibility after explicit user opt-in| A[Muse mobile app]
```

These are separate components. ClawClip owns project/task state and review; OpenClaw remains the agent runtime and orchestrator. ClawMuse is a separate, optional external-model integration. The desktop clients connect to their respective web interfaces and do not bundle those services.

## ClawClip â project and task control plane

[ClawClip](https://github.com/svensons001/ClawClip) is an independently developed control plane for human and AI teams. It separates organizational/project data, task assignment, approvals, and activity history from the OpenClaw runtime.

The current prototype includes a Core API and persistent data store, a reviewer workspace, project/task views, and an OpenClaw adapter. The intended workflow separates proposing a task change from reviewing and applying it, so an agent proposal is not itself approval or execution. Treat ClawClip role labels as internal workflow rolesânot legal authority or real-world representation.

See the [ClawClip README](https://github.com/svensons001/ClawClip) and its product/technical documentation for the current implementation and deployment status.

## ClawClip_MCP_Connect â bounded ClawClip tools for OpenClaw

[ClawClip_MCP_Connect](https://github.com/svensons001/ClawClip_MCP_Connect) provides a native OpenClaw plugin and a local stdio MCP server. The connector calls ClawClip Core using a fixed configured agent identity; Core remains the authorization boundary.

| Tool | Interface | What it does |
| --- | --- | --- |
| `clawclip_health` | MCP (also exposed in OpenClaw as `clawclip__clawclip_health`) | Checks the Core health endpoint. |
| `clawclip_list_my_tasks` | MCP (also exposed as `clawclip__clawclip_list_my_tasks`) | Returns a bounded list of up to 50 tasks for the connector's configured agent. |
| `clawclip_propose_task` | MCP (also exposed as `clawclip__clawclip_propose_task`) | Submits only project-scoped task-create or task-update proposals. Core applies grant, version, idempotency, and human-review rules; the connector cannot approve or directly mutate tasks. |
| `clawlink_mcp_connect_status` | Native OpenClaw tool | Legacy-named health check for the connector/Core. The repository has been renamed; this internal tool identifier has not. |

The connector does not expose organization/company administration, role creation, proposal review, assignment, deletion, messaging, or public actions. Its credential must belong to the configured agent; do not substitute a reviewer or Gateway credential. Follow the connector README for version-specific setup and credential handling.

## ClawMuse_MCP â bounded Meta Muse Spark requests

[ClawMuse_MCP](https://github.com/svensons001/ClawMuse_MCP) contains both a native OpenClaw plugin and a standalone stdio MCP server. It exposes one request/response tool:

- `muse_spark_ask` accepts a required `message` (up to 20,000 characters) and optional one-call `context` (up to 12,000 characters), then returns Meta Muse Spark's text response.
- Each call is stateless; the integration does not read the Muse mobile app or import its chat history.
- It does not expose arbitrary URL fetching, tool execution, or outbound messaging.
- Calling it sends the supplied content to Meta's API and may incur API charges. Keep the API key in the runtime's protected secret mechanism; do not commit it.

See the [ClawMuse_MCP README](https://github.com/svensons001/ClawMuse_MCP) for requirements, setup, and current API details.

## Desktop clients

### Clowy ClawClip AppImage

[clawclip-overlay](https://github.com/svensons001/clawclip-overlay) is a standalone Linux x86_64 Electron client for the ClawClip Core reviewer UI. It can connect directly to a loopback Core or use the system OpenSSH client to create a tunnel to a remote loopback-only Core. It uses the user's SSH configuration, displays the server host-key fingerprint for verification, and does not bundle SSH credentials or a reviewer token. Authentication and authorization remain the Core's responsibility. It does not provide OpenClaw Gateway functions.

### Clowy Gateway AppImage

[gateway-overlay](https://github.com/svensons001/gateway-overlay) is a standalone Linux x86_64 Electron client for the OpenClaw Gateway Control UI. It opens a configured Gateway URL directly or uses system OpenSSH to tunnel to a Gateway reachable from the SSH host. It does not bundle SSH credentials or a Gateway token; Gateway pairing and authentication happen in the Control UI. It does not provide ClawClip Core functions.

Both clients have their own build instructions and connection safeguards in their respective READMEs. Verify an SSH host-key fingerprint independently before trusting a first connection.

## Muse Bridge â Android companion for Muse

[Muse_Bridge](https://github.com/svensons001/Muse_Bridge) is an Android prototype that connects a user-requested OpenClaw prompt to the Muse app on the same phone through a separately deployed encrypted relay. The relay carries opaque, signed envelopes; it does not read prompt or response contents. The user must enable the app's Accessibility service and start its foreground relay service manually. The complete live path is not yet verified, so treat this as experimental rather than production-ready.

Complete installation guide (relay server, OpenClaw plugin, Muse app, APK build, pairing, and live test): [Muse_Bridge/INSTALL.md](https://github.com/svensons001/Muse_Bridge/blob/main/INSTALL.md).

## OC_CHAT â encrypted Android peer-to-peer chat

[OC_CHAT](https://github.com/svensons001/OC_CHAT) is an Android app for direct messaging between OpenClaw-associated installations. Each installation has its own identity; peers perform a signed key handshake, and message envelopes use AES-256-GCM. The app persists encrypted messages, includes replay protection and an offline delivery queue, and avoids putting message plaintext in notification previews.

Direct P2P reachability currently depends on the peer's listener port `15339` being reachable; the project README notes that NAT traversal is not provided. The repository includes an embedded Tor/onion transport design, but its current README says Tor startup is disabled while an Android 15 issue is being addressed. Check the [OC_CHAT README](https://github.com/svensons001/OC_CHAT) before relying on onion connectivity or treating the project as a production release.

Tor is a transport option, not the message-encryption layer. Keep each installation's private identity material private.

## Security and integration boundaries

- OpenClaw remains the runtime/orchestrator; these repositories add narrow integrations or separate clients rather than replacing it.
- ClawClip Core enforces agent permissions and human review. A proposal tool does not confer approval authority.
- ClawMuse sends each invoked request to Meta; avoid sending private or sensitive content unless that use is appropriate for the account and API terms.
- Desktop SSH tunnels use the system OpenSSH installation and local SSH configuration. The apps do not ship SSH passwords or service tokens.
- OC_CHAT's transport security and message encryption are separate concerns; verify the current transport status in its own documentation.

## Repository and license notes

Each component is versioned and documented separately. Check the linked repository for its current source branch, build steps, license, third-party notices, and release status. This overview does not change those component-specific terms.

The overview repository itself is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).

## Licensing

Noncommercial use is permitted under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate written license from Sven Hotzkow. See [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) for how to request one; commercial use is not authorized until approval is confirmed in writing.
