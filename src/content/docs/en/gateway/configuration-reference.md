---
summary: "Index of OpenClaw config sections, with a link to the page that documents each one"
title: "Configuration reference"
read_when:
  - You need exact field-level config semantics or defaults
  - You are validating channel, model, gateway, or tool config blocks
doc-schema-version: 1
---

Find the page that documents each key in `~/.openclaw/openclaw.json`. For setup recipes, see [Configuration](/en/gateway/configuration).

The config file is **JSON5**: comments and trailing commas are allowed. All fields are optional, and OpenClaw uses safe defaults for the ones you leave out.

`openclaw config schema` prints the live JSON Schema, including plugin and channel keys. If it disagrees with these pages, trust the schema. Agents should use the `gateway` tool action `config.schema.lookup` to read one path before editing it.

## Pages in this reference set

<a id="agent-defaults-multi-agent-sessions-and-messages" />
<a id="identity" />
<a id="channels" />
<a id="tools-and-custom-providers" />
<a id="worktreeroot" />
<a id="models" />
<a id="discovery" />
<a id="mdns-bonjour" />
<a id="wide-area-dns-sd" />
<a id="update" />
<a id="acp" />
<a id="wizard" />
<a id="bridge-legacy-removed" />
<a id="mcp" />
<a id="skills" />
<a id="plugins" />
<a id="codex-harness-plugin-config" />
<a id="canvas-widget-presenter" />
<a id="browser" />
<a id="ui" />
<a id="desktop" />
<a id="paired-node-desktops" />
<a id="gateway" />
<a id="gateway-field-details" />
<a id="openai-compatible-endpoints" />
<a id="multi-instance-isolation" />
<a id="gatewaytls" />
<a id="gatewayreload" />
<a id="cloud-worker-environments" />
<a id="crabbox-profile" />
<a id="static-ssh-development-profile" />
<a id="hooks" />
<a id="hook-http-contract" />
<a id="hook-agent-payload" />
<a id="hook-session-and-agent-policy" />
<a id="mapping-details" />
<a id="hook-retries-and-fan-out" />
<a id="gmail-integration" />
<a id="environment" />
<a id="env-inline-env-vars" />
<a id="env-var-substitution" />
<a id="secrets" />
<a id="secretsegressproxy" />
<a id="secretref" />
<a id="supported-credential-surface" />
<a id="secret-providers-config" />
<a id="auth-storage" />
<a id="config-includes-include" />
<a id="audit" />
<a id="logging" />
<a id="diagnostics" />
<a id="telemetry" />
<a id="automations-cron" />
<a id="cronfailurealert" />
<a id="media-model-template-variables" />

| Keys                                                          | Page                                                              |
| ------------------------------------------------------------- | ----------------------------------------------------------------- |
| `agents`, `bindings`, `session`, `messages`, `talk`           | [Agents](/en/gateway/config-agents)                                  |
| `channels`                                                    | [Channels](/en/gateway/config-channels)                              |
| `tools`, custom tool and model providers                      | [Tools and custom providers](/en/gateway/config-tools)               |
| `models`, `worktree*`, `discovery`, `update`, `acp`, `wizard` | [Runtime basics](/en/gateway/config-runtime)                         |
| `mcp`, `skills`, `plugins`, canvas widgets                    | [MCP, skills, and plugins](/en/gateway/config-extensions)            |
| `browser`, `ui`, `desktop`                                    | [Browser, UI, and desktop](/en/gateway/config-browser-ui-desktop)    |
| `gateway`                                                     | [Gateway](/en/gateway/config-gateway)                                |
| `gateway.sessionControl`                                      | [Session control opt-ins](#session-control-opt-ins)               |
| `cloudWorkers`                                                | [Cloud worker environments](/en/gateway/config-cloud-workers)        |
| `hooks`                                                       | [Hooks](/en/gateway/config-hooks)                                    |
| `env`, `secrets`, `auth`, `$include`                          | [Environment, secrets, and includes](/en/gateway/config-secrets-env) |
| `audit`, `logging`, `diagnostics`, `telemetry`                | [Observability](/en/gateway/config-observability)                    |
| `cron`, media model template variables                        | [Automations and media variables](/en/gateway/config-automation)     |
| `memory`                                                      | [Memory configuration](/en/reference/memory-config)                  |
| `storage.locations`                                           | [Storage locations](/en/concepts/storage-locations)                  |
| `database`                                                    | [PostgreSQL operator guide](/en/gateway/postgresql)                  |

## Session control opt-ins

<a id="publication-reader-opt-in" />
<a id="active-steering-opt-in" />
<a id="publication-writer-opt-in" />

These keys under `gateway.sessionControl` are independent of each other.

| Key                       | Type    | Default | Allows                                                                                                                                                          |
| ------------------------- | ------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `publicationReadEnabled`  | boolean | `false` | Restricted publication-reader connections. Device and source permissions are still required. See [Session Share](/en/plugins/session-share#outbound-gateway-pull). |
| `publicationWriteEnabled` | boolean | `false` | Restricted publication-writer requests. The source plugin must also enable its writer capability and admit the device.                                          |
| `steeringEnabled`         | boolean | `false` | Authenticated people to steer a run that is already active. It does not start idle sessions.                                                                    |

Turning a key off refuses new requests. A request that was already accepted may finish. When you retry a steering request, keep its original message ID.

## Related

- [Configuration](/en/gateway/configuration)
- [Configuration examples](/en/gateway/configuration-examples)
- [Doctor](/en/gateway/doctor)
- [Cloud Workers](/en/gateway/cloud-workers): the feature that the worker settings configure
- [Slash commands](/en/tools/slash-commands)
- [`openclaw configure`](/en/cli/configure): edit these settings through prompts
