---
summary: "Export OpenClaw metrics, traces and logs to an OpenTelemetry collector over OTLP/HTTP"
title: "OpenTelemetry export"
sidebarTitle: "OpenTelemetry export"
read_when:
  - You want to send OpenClaw model usage, message flow, or session metrics to an OpenTelemetry collector
  - You are wiring traces, metrics, or logs into Grafana, Datadog, Honeycomb, New Relic, Tempo, or another OTLP backend
  - You need the exact metric names, span names, or attribute shapes to build dashboards or alerts
---

The `diagnostics-otel` plugin exports OpenClaw **metrics**, **traces** and **logs** over **OTLP/HTTP (protobuf)**. Any collector or backend that accepts OTLP/HTTP works. Logs can also go to stdout as JSONL. Export is off by default.

For local file logs, see [Logging](/en/gateway/logging).

| Page                                                                               | Read it when                                                                                    |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Set up OpenTelemetry export](/en/gateway/opentelemetry/setup)                        | You want to install the plugin, turn export on, check exporter health, or turn it off.          |
| [OpenTelemetry configuration](/en/gateway/opentelemetry/configuration)                | You need the `diagnostics.otel` fields, the `OTEL_*` variables, or sampling and flush settings. |
| [Privacy and trace context](/en/gateway/opentelemetry/privacy-and-trace-context)      | You need to know what content leaves the process, or want to continue an upstream trace.        |
| [Model calls and exported metrics](/en/gateway/opentelemetry/model-calls-and-metrics) | You are building dashboards or alerts and need exact metric names and attributes.               |
| [Exported spans and diagnostic events](/en/gateway/opentelemetry/spans-and-events)    | You are reading traces or subscribing a plugin to diagnostic events.                            |

## Find a section

- <a id="quick-start" />[Quick start](/en/gateway/opentelemetry/setup#quick-start)
- <a id="signals-exported" />[Signals exported](/en/gateway/opentelemetry/configuration#signals-exported)
- <a id="which-processes-export" />[Which processes export](/en/gateway/opentelemetry/setup#which-processes-export)
- <a id="exporter-health" />[Exporter health](/en/gateway/opentelemetry/setup#exporter-health)
- <a id="configuration-reference" />[Configuration reference](/en/gateway/opentelemetry/configuration#configuration-reference)
- <a id="environment-variables" />[Environment variables](/en/gateway/opentelemetry/configuration#environment-variables)
- <a id="continue-an-upstream-websocket-trace" />[Continue an upstream WebSocket trace](/en/gateway/opentelemetry/privacy-and-trace-context#continue-an-upstream-websocket-trace)
- <a id="privacy-and-content-capture" />[Privacy and content capture](/en/gateway/opentelemetry/privacy-and-trace-context#privacy-and-content-capture)
- <a id="sampling-and-flushing" />[Sampling and flushing](/en/gateway/opentelemetry/configuration#sampling-and-flushing)
- <a id="model-call-observation-units" />[Model-call observation units](/en/gateway/opentelemetry/model-calls-and-metrics#model-call-observation-units)
- <a id="claude-code-cli-model-call-fidelity" />[Claude Code CLI model-call fidelity](/en/gateway/opentelemetry/model-calls-and-metrics#claude-code-cli-model-call-fidelity)
- <a id="exported-metrics" />[Exported metrics](/en/gateway/opentelemetry/model-calls-and-metrics#exported-metrics)
- <a id="gateway-rpc" />[Gateway RPC](/en/gateway/opentelemetry/model-calls-and-metrics#gateway-rpc)
- <a id="model-usage" />[Model usage](/en/gateway/opentelemetry/model-calls-and-metrics#model-usage)
- <a id="message-flow" />[Message flow](/en/gateway/opentelemetry/model-calls-and-metrics#message-flow)
- <a id="talk" />[Talk](/en/gateway/opentelemetry/model-calls-and-metrics#talk)
- <a id="queues-and-sessions" />[Queues and sessions](/en/gateway/opentelemetry/model-calls-and-metrics#queues-and-sessions)
- <a id="session-liveness-telemetry" />[Session liveness telemetry](/en/gateway/opentelemetry/model-calls-and-metrics#session-liveness-telemetry)
- <a id="gateway-event-loop-observation-windows" />[Gateway event-loop observation windows](/en/gateway/opentelemetry/model-calls-and-metrics#gateway-event-loop-observation-windows)
- <a id="harness-lifecycle" />[Harness lifecycle](/en/gateway/opentelemetry/model-calls-and-metrics#harness-lifecycle)
- <a id="tool-execution-and-loop-detection" />[Tool execution and loop detection](/en/gateway/opentelemetry/model-calls-and-metrics#tool-execution-and-loop-detection)
- <a id="exec" />[Exec](/en/gateway/opentelemetry/model-calls-and-metrics#exec)
- <a id="diagnostics-internals-(memory%2C-payloads%2C-exporter-health)" /><a id="diagnostics-internals-memory-payloads-exporter-health" />[Diagnostics internals (memory, payloads, exporter health)](/en/gateway/opentelemetry/model-calls-and-metrics#diagnostics-internals-memory-payloads-exporter-health)
- <a id="exported-spans" />[Exported spans](/en/gateway/opentelemetry/spans-and-events#exported-spans)
- <a id="diagnostic-event-catalog" />[Diagnostic event catalog](/en/gateway/opentelemetry/spans-and-events#diagnostic-event-catalog)
- <a id="without-an-exporter" />[Without an exporter](/en/gateway/opentelemetry/setup#without-an-exporter)
- <a id="disable" />[Disable](/en/gateway/opentelemetry/setup#disable)

## Related

- [Logging](/en/gateway/logging) - file logs, console output, CLI tailing, and the Control UI Logs tab
- [Diagnostics flags](/en/diagnostics/flags) - targeted debug-log flags
- [Diagnostics export](/en/gateway/diagnostics) - operator support-bundle tool (separate from OTEL export)
- [Configuration reference](/en/gateway/config-observability#diagnostics) - full `diagnostics.*` field reference
- [Prometheus metrics](/en/gateway/prometheus) - expose diagnostics as Prometheus text metrics through the diagnostics-prometheus plugin
- [Audit history](/en/gateway/audit) - the audit ledger alongside these traces
