---
summary: "Hubs that link the main OpenClaw docs"
read_when:
  - You want a complete map of the documentation
title: "Docs hubs"
---

<Note>
If you are new to OpenClaw, start with [Getting Started](/en/start/getting-started).
</Note>

Use these hubs to discover more of the documentation, including deep dives and reference docs that don't appear in the left nav.

## Start here

- [Index](/en/)
- [Getting Started](/en/start/getting-started)
- [Onboarding](/en/start/onboarding)
- [Setup](/en/start/setup)
- [Dashboard](/en/web/dashboard) - on the Gateway host it opens at `http://127.0.0.1:18789/`
- [Help](/en/help)
- [Docs directory](/en/start/docs-directory)
- [Configuration](/en/gateway/configuration)
- [Configuration examples](/en/gateway/configuration-examples)
- [OpenClaw assistant](/en/start/openclaw)
- [Lore](/en/start/lore)

## Installation + updates

- [Install overview](/en/install)
- [Installer internals](/en/install/installer)
- [Docker](/en/install/docker)
- [Nix](/en/install/nix)
- [Updating / rollback](/en/install/updating)
- [Bun workflow](/en/install/bun)

## Core concepts

- [Architecture](/en/concepts/architecture)
- [Features](/en/concepts/features)
- [Network hub](/en/network)
- [Agent runtime](/en/concepts/agent)
- [Agent workspace](/en/concepts/agent-workspace)
- [Memory](/en/concepts/memory)
- [Agent loop](/en/concepts/agent-loop)
- [Streaming + chunking](/en/concepts/streaming)
- [Multi-agent routing](/en/concepts/multi-agent)
- [Compaction](/en/concepts/compaction)
- [Sessions](/en/concepts/session)
- [Session pruning](/en/concepts/session-pruning)
- [Session tools](/en/concepts/session-tool)
- [Queue](/en/concepts/queue)
- [Slash commands](/en/tools/slash-commands)
- [RPC adapters](/en/reference/rpc)
- [TypeBox schemas](/en/concepts/typebox)
- [Timezone handling](/en/concepts/timezone)
- [Presence](/en/concepts/presence)
- [Discovery + transports](/en/gateway/discovery)
- [Bonjour](/en/gateway/bonjour)
- [Channel routing](/en/channels/channel-routing)
- [Groups](/en/channels/groups)
- [Group messages](/en/channels/group-messages)
- [Model failover](/en/concepts/model-failover)
- [OAuth](/en/concepts/oauth)

## Providers + ingress

- [Chat channels hub](/en/channels)
- [Model providers hub](/en/providers)
- [Discord](/en/channels/discord)
- [iMessage](/en/channels/imessage)
- [Mattermost](/en/channels/mattermost)
- [QQ Bot](/en/channels/qqbot)
- [Signal](/en/channels/signal)
- [Slack](/en/channels/slack)
- [Telegram](/en/channels/telegram)
- [WebChat](/en/web/webchat)
- [WhatsApp](/en/channels/whatsapp)
- [Location parsing](/en/channels/location)
- [Webhooks](/en/automation/cron-jobs#webhooks)
- [Gmail Pub/Sub](/en/automation/cron-jobs#gmail-pubsub-integration)

## Gateway + operations

- [Gateway runbook](/en/gateway)
- [Network model](/en/network#core-model)
- [Gateway pairing](/en/gateway/pairing)
- [Gateway lock](/en/gateway/gateway-lock)
- [Background process](/en/gateway/background-process)
- [Health](/en/gateway/health)
- [Heartbeat](/en/gateway/heartbeat)
- [Doctor](/en/gateway/doctor)
- [Logging](/en/gateway/logging)
- [Sandboxing](/en/gateway/sandboxing)
- [Dashboard](/en/web/dashboard)
- [Control UI](/en/web/control-ui)
- [Remote access](/en/gateway/remote)
- [macOS SSH tunnel](/en/gateway/remote#macos-persistent-ssh-tunnel-via-launchagent)
- [Tailscale](/en/gateway/tailscale)
- [Security](/en/gateway/security)
- [Troubleshooting](/en/gateway/troubleshooting)

## Tools + automation

- [Tools surface](/en/tools)
- [CLI reference](/en/cli)
- [Exec tool](/en/tools/exec)
- [PDF tool](/en/tools/pdf)
- [Elevated mode](/en/tools/elevated)
- [Cron jobs](/en/automation/cron-jobs)
- [Automation](/en/automation)
- [Thinking + verbose](/en/tools/thinking)
- [Models](/en/concepts/models)
- [Sub-agents](/en/tools/subagents)
- [Agent send CLI](/en/tools/agent-send)
- [Terminal UI](/en/web/tui)
- [Browser control](/en/tools/browser)
- [Browser (Linux troubleshooting)](/en/tools/browser/troubleshooting#linux)
- [Polls](/en/cli/message)

## Nodes, media, voice

- [Nodes overview](/en/nodes)
- [Camera](/en/nodes/camera)
- [Images](/en/nodes/images)
- [Audio](/en/nodes/audio)
- [Location command](/en/nodes/location-command)
- [Voice wake](/en/nodes/voicewake)
- [Talk mode](/en/nodes/talk)

## Platforms

- [Platforms overview](/en/platforms)
- [macOS](/en/platforms/macos)
- [iOS](/en/platforms/ios)
- [Android](/en/platforms/android)
- [Windows Hub](/en/platforms/windows)
- [Linux](/en/platforms/linux)
- [Web surfaces](/en/web)

## macOS companion app (advanced)

- [macOS dev setup](https://github.com/openclaw/openclaw/blob/main/contributing/platforms/mac/dev-setup.md)
- [macOS menu bar](/en/platforms/mac/menu-bar)
- [macOS voice wake](/en/platforms/mac/voicewake)
- [macOS voice overlay](/en/platforms/mac/voice-overlay)
- [macOS WebChat](/en/platforms/mac/webchat)
- [macOS widget panel](/en/platforms/mac/canvas)
- [macOS gateway (launchd)](/en/platforms/mac/bundled-gateway)
- [macOS health](/en/platforms/mac/health)
- [macOS icon](/en/platforms/mac/icon)
- [macOS logging](/en/platforms/mac/logging)
- [macOS permissions](/en/platforms/mac/permissions)
- [macOS remote](/en/platforms/mac/remote)
- [macOS signing](/en/platforms/mac/signing)
- [macOS XPC](/en/platforms/mac/xpc)
- [macOS skills](/en/platforms/mac/skills)
- [macOS Peekaboo](/en/platforms/mac/peekaboo)

## Plugins

- [Plugins overview](/en/tools/plugin)
- [Building plugins](/en/plugins/building-plugins)
- [Plugin hooks](/en/plugins/hooks)
- [Plugin manifest](/en/plugins/manifest)
- [Agent tools](/en/plugins/building-plugins#registering-agent-tools)
- [Plugin bundles](/en/plugins/bundles)
- [ClawHub](/en/clawhub)
- [Adding capabilities](/en/plugins/adding-capabilities)
- [Voice call plugin](/en/plugins/voice-call)
- [Zalo user plugin](/en/plugins/zalouser)

## Workspace + templates

- [Skills](/en/tools/skills)
- [ClawHub](/en/clawhub)
- [Skills config](/en/tools/skills-config)
- [Default AGENTS](/en/reference/AGENTS.default)
- [Templates: AGENTS](/en/reference/templates/AGENTS)
- [Templates: BOOTSTRAP](/en/reference/templates/BOOTSTRAP)
- [Retired HEARTBEAT.md workspace file](/en/reference/templates/HEARTBEAT)
- [Templates: IDENTITY](/en/reference/templates/IDENTITY)
- [Templates: SOUL](/en/reference/templates/SOUL)
- [Templates: AGENTS](/en/reference/templates/AGENTS)
- [Templates: USER](/en/reference/templates/USER)

## Project

- [Credits](/en/reference/credits)

## Testing + release

- [Testing](https://github.com/openclaw/openclaw/blob/main/contributing/reference/test.md)
- [Release policy](https://github.com/openclaw/openclaw/blob/main/contributing/reference/RELEASING.md)
- [Device models](/en/reference/device-models)

## Related

- [Getting started](/en/start/getting-started)
