---
summary: "Run OpenClaw on a Linux server or cloud VPS — provider picker, architecture, and tuning"
read_when:
  - You want to run the Gateway on a Linux server or cloud VPS
  - You need a quick map of hosting guides
  - You want generic Linux server tuning for OpenClaw
title: "Linux server"
sidebarTitle: "Linux Server"
---

Run the OpenClaw Gateway on any Linux server or cloud VPS.

## Pick a provider

<CardGroup cols={2}>
  <Card title="Azure" href="/en/install/azure">Linux VM</Card>
  <Card title="Boat" href="/en/install/boat">Ubuntu sandbox with private SSH forwarding</Card>
  <Card title="Daytona" href="/en/install/daytona">Cloud sandbox with preview URLs</Card>
  <Card title="DigitalOcean" href="/en/install/digitalocean">Simple paid VPS</Card>
  <Card title="exe.dev" href="/en/install/exe-dev">VM with HTTPS proxy</Card>
  <Card title="Fly.io" href="/en/install/fly">Fly Machines</Card>
  <Card title="GCP" href="/en/install/gcp">Compute Engine</Card>
  <Card title="Hetzner" href="/en/install/hetzner">Docker on Hetzner VPS</Card>
  <Card title="Hostinger" href="/en/install/hostinger">VPS with one-click setup</Card>
  <Card title="Northflank" href="/en/install/northflank">One-click, browser setup</Card>
  <Card title="Oracle Cloud" href="/en/install/oracle">Always Free ARM tier</Card>
  <Card title="Railway" href="/en/install/railway">One-click, browser setup</Card>
  <Card title="Render" href="/en/install/render">Managed web service</Card>
  <Card title="Raspberry Pi" href="/en/install/raspberry-pi">ARM self-hosted</Card>
  <Card title="Upstash Box" href="/en/install/upstash">SSH-managed sandbox box</Card>
</CardGroup>

**AWS (EC2 / Lightsail / free tier)** also works well; see this
[community video walkthrough](https://x.com/techfrenAJ/status/2014934471095812547).

## How cloud setups work

- The **Gateway runs on the VPS** and owns state + workspace.
- You connect from your laptop or phone via the **Control UI** or **Tailscale/SSH**.
- Treat the VPS as the source of truth and **back up** the state + workspace regularly.
- Secure default: keep the Gateway on loopback and access it via SSH tunnel or Tailscale Serve.
  If you bind to `lan` or `tailnet`, the Gateway requires a shared secret
  (`gateway.auth.token` or `gateway.auth.password`) unless auth is delegated to a
  trusted proxy.

Related pages: [Gateway remote access](/en/gateway/remote), [Platforms hub](/en/platforms).

## Harden admin access first

Before you install OpenClaw on a public VPS, decide how you want to administer
the box itself.

- For Tailnet-only admin access: install Tailscale first, join the VPS to your
  tailnet, verify a second SSH session over the Tailscale IP or MagicDNS name,
  then restrict public SSH.
- Without Tailscale: apply the equivalent hardening for your SSH path before
  exposing more services.
- This is separate from Gateway access. You can still keep OpenClaw bound to
  loopback and use an SSH tunnel or Tailscale Serve for the dashboard.

Tailscale-specific Gateway options live in [Tailscale](/en/gateway/tailscale).

## Shared company agent on a VPS

Running a single agent for a team is a valid setup when every user is in the
same trust boundary and the agent is business-only.

- Keep it on a dedicated runtime (VPS/VM/container + dedicated OS user/accounts).
- Do not sign that runtime into personal Apple/Google accounts or personal browser/password-manager profiles.
- If users are adversarial to each other, split by gateway/host/OS user.

Security model details: [Security](/en/gateway/security).

## Using nodes with a VPS

You can keep the Gateway in the cloud and pair **nodes** on your local devices
(Mac/iOS/Android/headless). Nodes provide local screen/camera and `system.run`
capabilities while the Gateway stays in the cloud. A paired Mac can also present
hosted widgets in its native panel.

Docs: [Nodes](/en/nodes), [Nodes CLI](/en/cli/nodes).

## Startup tuning for small VMs and ARM hosts

If packaged CLI commands feel slow on low-power VMs (or ARM hosts), use Node's
module compile cache for individual commands, not the Gateway service:

```bash
mkdir -p /var/tmp/openclaw-compile-cache
NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache openclaw status
```

- The first run fills the cache; later runs start faster.
- Do not set `OPENCLAW_NO_RESPAWN` or `NODE_COMPILE_CACHE` for the Gateway service, because they can block updates. If you did, follow the [update recovery steps](/en/install/updating#startup-tuning-blocks-updates). See also the [Gateway cache policy](/en/gateway#module-compile-cache).
- For Raspberry Pi specifics, see [Raspberry Pi](/en/install/raspberry-pi).

### systemd tuning checklist (optional)

Use SSD-backed disks for the state directory. On a slow host, give the service
more time to start:

```bash
systemctl --user edit openclaw-gateway.service
```

```ini
[Service]
TimeoutStartSec=90
```

If you installed a system unit instead, use
`sudo systemctl edit openclaw-gateway.service`. The managed unit already restarts
the Gateway after a failure; see the [Gateway runbook](/en/gateway).

For Linux OOM behavior, child process victim selection, and `exit 137`
diagnostics, see [Linux memory pressure and OOM kills](/en/platforms/linux#memory-pressure-and-oom-kills).

## Related

- [Install overview](/en/install)
- [DigitalOcean](/en/install/digitalocean)
- [Fly.io](/en/install/fly)
- [Hetzner](/en/install/hetzner)
- [Ansible](/en/install/ansible) — automated deployment to remote Debian/Ubuntu servers with Tailscale VPN and firewall isolation
- [Kubernetes](/en/install/kubernetes) — a minimal Kustomize starting point when you run the Gateway on a cluster instead of a single VPS
- [macOS VMs](/en/install/macos-vm) — a sandboxed macOS VM when you need macOS itself (iMessage) rather than a Linux host
