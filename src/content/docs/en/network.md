---
summary: "Network hub: gateway surfaces, pairing, discovery, and security"
read_when:
  - You need the network architecture + security overview
  - You are debugging local vs tailnet access or pairing
  - You want the main list of networking docs
title: "Network"
---

This hub links the core docs for how OpenClaw connects, pairs, and secures
devices across localhost, LAN, and tailnet.

## Core model

The Gateway (`openclaw gateway`) owns the channel connections and serves clients over WebSocket.

- **Loopback first**: the Gateway WS defaults to `ws://127.0.0.1:18789`.
  To listen beyond loopback, you must set a token or password, or configure `trusted-proxy` auth.
- **One Gateway per host** is recommended. For isolation, run multiple gateways with isolated profiles and ports ([Multiple Gateways](/en/gateway/multiple-gateways)).
- **Hosted widget documents** are served on the same port as the Gateway (`/__openclaw__/canvas/`), protected by Gateway auth when bound beyond loopback.
- **Remote access** is typically an SSH tunnel or Tailscale VPN ([Remote Access](/en/gateway/remote)).

Key references:

- [Gateway architecture](/en/concepts/architecture)
- [Gateway protocol](/en/gateway/protocol)
- [Gateway runbook](/en/gateway)
- [Web surfaces + bind modes](/en/web)

## Pairing + identity

- [Pairing overview (DM + nodes)](/en/channels/pairing)
- [Gateway-owned node pairing](/en/gateway/pairing)
- [Devices CLI (pairing + token rotation)](/en/cli/devices)
- [Pairing CLI (DM approvals)](/en/cli/pairing)

Local trust:

- Clients that connect directly over loopback, without proxy headers, can be paired automatically.
- Tailnet and LAN clients need your approval, even on the same machine.

## Discovery + transports

- [Discovery and transports](/en/gateway/discovery)
- [Bonjour / mDNS](/en/gateway/bonjour)
- [Remote access (SSH)](/en/gateway/remote)
- [Tailscale](/en/gateway/tailscale)

## Nodes + transports

- [Nodes overview](/en/nodes)
- [Node runbook: iOS](/en/platforms/ios)
- [Node runbook: Android](/en/platforms/android)

## Security

- [Security overview](/en/gateway/security)
- [Gateway config reference](/en/gateway/configuration-reference)
- [Troubleshooting](/en/gateway/troubleshooting)
- [Doctor](/en/gateway/doctor)

## Related

- [Gateway runbook](/en/gateway)
- [Remote access](/en/gateway/remote)
