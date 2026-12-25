---
summary: "RPC method families, discovery, session list bootstrap, and event families"
read_when:
  - Looking up a gateway RPC method and its scope
  - Bootstrapping a session list or subscribing to event families
  - Implementing node helper methods or exec lifecycle handling
title: "Gateway protocol RPC methods"
sidebarTitle: "RPC methods"
doc-schema-version: 1
---

Find the page that describes a method or event.

## RPC method families

`hello-ok.features.methods` lists the methods a Gateway offers, including those from loaded
plugins. The list is not complete: some methods, such as `push.test`, `web.login.start`,
`web.login.wait`, and `sessions.usage`, work but are not listed.

## What each page covers

| Page                                                                               | Covers                                                                                                     |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [System and channel methods](/en/gateway/protocol/rpc-system-and-channels)            | Status, models, usage, memory, channels, login, plugins, sending messages, logs, and the operator terminal |
| [Talk, config, and agent methods](/en/gateway/protocol/rpc-talk-config-and-agents)    | Talk, TTS, secrets, config, updates, the wizard, agents, workspaces, artifacts, and environments           |
| [Session control](/en/gateway/protocol/rpc-session-control)                           | Sending messages, sessions, history, and stopping runs                                                     |
| [Devices, nodes, and approvals](/en/gateway/protocol/rpc-devices-nodes-and-approvals) | Pairing, node commands, approvals, Control UI commands, and automations                                    |
| [Session list bootstrap and events](/en/gateway/protocol/rpc-bootstrap-and-events)    | Session lists, subscriptions, all events, and node exec events                                             |
| [Operator methods](/en/gateway/protocol/operator-methods)                             | Commands, tools, skills, and `models.list`                                                                 |

## Where each section moved

Links to the old single-page version lead to these pages.

- <a id="system-and-identity" />[System and identity](/en/gateway/protocol/rpc-system-and-channels#system-and-identity)
- <a id="models-and-usage" />[Models and usage](/en/gateway/protocol/rpc-system-and-channels#models-and-usage)
- <a id="channels-and-login-helpers" />[Channels and login helpers](/en/gateway/protocol/rpc-system-and-channels#channels-and-login-helpers)
- <a id="plugin-management" />[Plugin management](/en/gateway/protocol/rpc-system-and-channels#plugin-management)
- <a id="messaging-and-logs" />[Messaging and logs](/en/gateway/protocol/rpc-system-and-channels#messaging-and-logs)
- <a id="operator-terminal" />[Operator terminal](/en/gateway/protocol/rpc-system-and-channels#operator-terminal)
- <a id="talk-and-tts" />[Talk and TTS](/en/gateway/protocol/rpc-talk-config-and-agents#talk-and-tts)
- <a id="secrets%2C-config%2C-update%2C-and-wizard" />[Secrets, config, update, and wizard](/en/gateway/protocol/rpc-talk-config-and-agents#secrets%2C-config%2C-update%2C-and-wizard)
- <a id="secrets-config-update-and-wizard" />[Secrets, config, update, and wizard](/en/gateway/protocol/rpc-talk-config-and-agents#secrets-config-update-and-wizard)
- <a id="agent-and-workspace-helpers" />[Agent and workspace helpers](/en/gateway/protocol/rpc-talk-config-and-agents#agent-and-workspace-helpers)
- <a id="session-control" />[Session control](/en/gateway/protocol/rpc-session-control#session-control)
- <a id="device-pairing-and-device-tokens" />[Device pairing and device tokens](/en/gateway/protocol/rpc-devices-nodes-and-approvals#device-pairing-and-device-tokens)
- <a id="node-pairing%2C-invoke%2C-and-pending-work" />[Node pairing, invoke, and pending work](/en/gateway/protocol/rpc-devices-nodes-and-approvals#node-pairing%2C-invoke%2C-and-pending-work)
- <a id="node-pairing-invoke-and-pending-work" />[Node pairing, invoke, and pending work](/en/gateway/protocol/rpc-devices-nodes-and-approvals#node-pairing-invoke-and-pending-work)
- <a id="approval-families" />[Approval families](/en/gateway/protocol/rpc-devices-nodes-and-approvals#approval-families)
- <a id="control-ui-commands" />[Control UI commands](/en/gateway/protocol/rpc-devices-nodes-and-approvals#control-ui-commands)
- <a id="automation%2C-skills%2C-and-tools" />[Automation, skills, and tools](/en/gateway/protocol/rpc-devices-nodes-and-approvals#automation%2C-skills%2C-and-tools)
- <a id="automation-skills-and-tools" />[Automation, skills, and tools](/en/gateway/protocol/rpc-devices-nodes-and-approvals#automation-skills-and-tools)
- <a id="session-list-bootstrap" />[Session list bootstrap](/en/gateway/protocol/rpc-bootstrap-and-events#session-list-bootstrap)
- <a id="common-event-families" />[Common event families](/en/gateway/protocol/rpc-bootstrap-and-events#common-event-families)
- <a id="node-helper-methods" />[Node helper methods](/en/gateway/protocol/rpc-bootstrap-and-events#node-helper-methods)
- <a id="node-exec-lifecycle-events" />[Node exec lifecycle events](/en/gateway/protocol/rpc-bootstrap-and-events#node-exec-lifecycle-events)
