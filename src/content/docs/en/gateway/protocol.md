---
summary: "Gateway WebSocket protocol: handshake, frames, versioning"
read_when:
  - Implementing or updating gateway WS clients
  - Debugging protocol mismatches or connect failures
  - Regenerating protocol schema/models
title: "Gateway protocol"
doc-schema-version: 1
---

Clients and nodes talk to the Gateway over one WebSocket protocol. This includes the CLI, the Control UI, the macOS, iOS and Android apps, and headless nodes. Each client declares a **role** and **scopes** when it connects.

Message types are defined as TypeBox schemas in [`packages/gateway-protocol/src/schema.ts`](https://github.com/openclaw/openclaw/blob/main/packages/gateway-protocol/src/schema.ts).

To build a client, start with [Building a Gateway client](/en/gateway/clients).

<a id="scope" />
<a id="what-each-page-covers" />

## Pages

- [Transport and framing](/en/gateway/protocol/transport) — gateway WS transport: packages, frame shapes, limits, and WebRTC Talk control.
- [Handshake and roles](/en/gateway/protocol/handshake) — connect frame, hello-ok payload, client capabilities, roles, and scopes.
- [Presence and events](/en/gateway/protocol/presence) — presence snapshots, node host stats, and broadcast event scoping.
- [RPC methods](/en/gateway/protocol/rpc-methods) — RPC method families, discovery, session list bootstrap, and event families, including the [cron inventory invalidation](/en/gateway/protocol/rpc-bootstrap-and-events#common-event-families).
- [Ledger RPCs](/en/gateway/protocol/ledgers) — audit ledger RPCs, their scopes, cursors, and payloads.
- [Operator methods](/en/gateway/protocol/operator-methods) — operator helper methods, exec approvals, and agent delivery fallback.
- [Versioning](/en/gateway/protocol/versioning) — protocol version constants, the N-1 node window, and client defaults.
- [Auth and device identity](/en/gateway/protocol/auth) — handshake auth paths, device identity, pairing signatures, and TLS pinning.

## Find a section

- <a id="npm-packages" />[npm packages](/en/gateway/protocol/transport#npm-packages)
- <a id="transport-and-framing" />[Transport and framing](/en/gateway/protocol/transport#transport-and-framing)
- <a id="gateway-controlled-webrtc-talk" />[Gateway-controlled WebRTC Talk](/en/gateway/protocol/transport#gateway-controlled-webrtc-talk)
- <a id="handshake" />[Handshake](/en/gateway/protocol/handshake#handshake)
- <a id="worker-role-and-closed-protocol" />[Worker role and closed protocol](/en/gateway/protocol/handshake#worker-role-and-closed-protocol)
- <a id="client-capabilities" />[Client capabilities](/en/gateway/protocol/handshake#client-capabilities)
- <a id="node-connect-example" />[Node connect example](/en/gateway/protocol/handshake#node-connect-example)
- <a id="roles-and-scopes" />[Roles and scopes](/en/gateway/protocol/handshake#roles-and-scopes)
- <a id="caps%2Fcommands%2Fpermissions-(node)" />[Caps/commands/permissions (node)](</gateway/protocol/handshake#caps%2Fcommands%2Fpermissions-(node)>)
- <a id="caps/commands/permissions-node" />[Caps/commands/permissions (node)](/en/gateway/protocol/handshake#caps/commands/permissions-node)
- <a id="presence" />[Presence](/en/gateway/protocol/presence#presence)
- <a id="node-host-stats" />[Node host stats](/en/gateway/protocol/presence#node-host-stats)
- <a id="node-background-alive-event" />[Node background alive event](/en/gateway/protocol/presence#node-background-alive-event)
- <a id="broadcast-event-scoping" />[Broadcast event scoping](/en/gateway/protocol/presence#broadcast-event-scoping)
- <a id="rpc-method-families" />[RPC method families](/en/gateway/protocol/rpc-methods#rpc-method-families)
- <a id="system-and-identity" />[System and identity](/en/gateway/protocol/rpc-methods#system-and-identity)
- <a id="models-and-usage" />[Models and usage](/en/gateway/protocol/rpc-methods#models-and-usage)
- <a id="channels-and-login-helpers" />[Channels and login helpers](/en/gateway/protocol/rpc-methods#channels-and-login-helpers)
- <a id="plugin-management" />[Plugin management](/en/gateway/protocol/rpc-methods#plugin-management)
- <a id="messaging-and-logs" />[Messaging and logs](/en/gateway/protocol/rpc-methods#messaging-and-logs)
- <a id="operator-terminal" />[Operator terminal](/en/gateway/protocol/rpc-methods#operator-terminal)
- <a id="talk-and-tts" />[Talk and TTS](/en/gateway/protocol/rpc-methods#talk-and-tts)
- <a id="secrets-config-update-and-wizard" />[Secrets, config, update, and wizard](/en/gateway/protocol/rpc-methods#secrets-config-update-and-wizard)
- <a id="agent-and-workspace-helpers" />[Agent and workspace helpers](/en/gateway/protocol/rpc-methods#agent-and-workspace-helpers)
- <a id="session-control" />[Session control](/en/gateway/protocol/rpc-methods#session-control)
- <a id="device-pairing-and-device-tokens" />[Device pairing and device tokens](/en/gateway/protocol/rpc-methods#device-pairing-and-device-tokens)
- <a id="node-pairing-invoke-and-pending-work" />[Node pairing, invoke, and pending work](/en/gateway/protocol/rpc-methods#node-pairing-invoke-and-pending-work)
- <a id="approval-families" />[Approval families](/en/gateway/protocol/rpc-methods#approval-families)
- <a id="control-ui-commands" />[Control UI commands](/en/gateway/protocol/rpc-methods#control-ui-commands)
- <a id="automation-skills-and-tools" />[Automation, skills, and tools](/en/gateway/protocol/rpc-methods#automation-skills-and-tools)
- <a id="session-list-bootstrap" />[Session list bootstrap](/en/gateway/protocol/rpc-methods#session-list-bootstrap)
- <a id="common-event-families" />[Common event families](/en/gateway/protocol/rpc-methods#common-event-families)
- <a id="node-helper-methods" />[Node helper methods](/en/gateway/protocol/rpc-methods#node-helper-methods)
- <a id="node-exec-lifecycle-events" />[Node exec lifecycle events](/en/gateway/protocol/rpc-methods#node-exec-lifecycle-events)
- <a id="audit-ledger-rpc" />[Audit ledger RPC](/en/gateway/protocol/ledgers#audit-ledger-rpc)
- <a id="operator-helper-methods" />[Operator helper methods](/en/gateway/protocol/operator-methods#operator-helper-methods)
- <a id="models.list-views" />[`models.list` views](/en/gateway/protocol/operator-methods#models.list-views)
- <a id="models-list-views" />[`models.list` views](/en/gateway/protocol/operator-methods#models-list-views)
- <a id="exec-approvals" />[Exec approvals](/en/gateway/protocol/operator-methods#exec-approvals)
- <a id="agent-delivery-fallback" />[Agent delivery fallback](/en/gateway/protocol/operator-methods#agent-delivery-fallback)
- <a id="versioning" />[Versioning](/en/gateway/protocol/versioning#versioning)
- <a id="client-constants" />[Client constants](/en/gateway/protocol/versioning#client-constants)
- <a id="auth" />[Auth](/en/gateway/protocol/auth#auth)
- <a id="device-identity-and-pairing" />[Device identity and pairing](/en/gateway/protocol/auth#device-identity-and-pairing)
- <a id="device-auth-migration-diagnostics" />[Device auth migration diagnostics](/en/gateway/protocol/auth#device-auth-migration-diagnostics)
- <a id="tls-and-pinning" />[TLS and pinning](/en/gateway/protocol/auth#tls-and-pinning)

## Related

- [Building a Gateway client](/en/gateway/clients)
- [Embedding OpenClaw](/en/gateway/embedding)
- [Gateway runbook](/en/gateway)
- [Operator scopes](/en/gateway/operator-scopes) — the scopes protocol methods are authorized against
- [Audit history](/en/gateway/audit) — metadata-only activity history and decision receipts
- [Pairing](/en/channels/pairing) — approve who can DM you and which nodes can join
- [Cloud Workers](/en/gateway/cloud-workers) — worker sessions driven over this protocol
- [Tools invoke API](/en/gateway/tools-invoke-http-api) — invoke a single tool directly via the Gateway HTTP endpoint
