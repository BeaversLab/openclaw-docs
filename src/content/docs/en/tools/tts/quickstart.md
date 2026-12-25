---
summary: "Turn on text-to-speech, pick a provider, and send a first audio reply"
title: "Text-to-speech quickstart"
read_when:
  - You are enabling text-to-speech for the first time
  - You need the list of supported speech providers and their auth env vars
  - You want to confirm TTS works from chat
---

## Quick start

<Steps>
  <Step title="Pick a provider">
    OpenAI and ElevenLabs are the most reliable hosted options. Microsoft and
    Local CLI work without an API key. See the [provider matrix](#supported-providers)
    for the full list.
  </Step>
  <Step title="Set the API key">
    Export the env var for your provider (for example `OPENAI_API_KEY`,
    `ELEVENLABS_API_KEY`). Microsoft and Local CLI need no key.
  </Step>
  <Step title="Enable in config">
    Set `tts.auto: "always"` and `tts.provider`:

    ```json5
    {
      tts: {
        auto: "always",
        provider: "elevenlabs",
      },
    }
    ```

  </Step>
  <Step title="Try it in chat">
    `/tts status` shows the current state. `/tts audio Hello from OpenClaw`
    sends a one-off audio reply.
  </Step>
</Steps>

<Note>
Auto-TTS is **off** by default. Until you turn it on, replies stay text unless you ask
for audio or use `/tts`. When `tts.provider` is unset, OpenClaw picks the first
configured provider.

Feishu and WhatsApp voice notes can need `ffmpeg` on the Gateway host. See
[TTS output](/en/tools/tts/output).
</Note>

## Supported providers

{/* openclaw-plugin-inventory:speech-start */}

<!-- Generated from plugin manifests. Run `pnpm plugins:inventory:gen` to rebuild. -->

These repository plugins serve text-to-speech, and availability on your host depends on installation, configuration, and credentials.
Run `openclaw infer tts providers` to see providers on this host.

| Provider id     | Plugin                                                    | Availability                                                            |
| --------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| `azure`         | [azure-speech](/en/plugins/reference/azure-speech)           | Included in OpenClaw                                                    |
| `azure-speech`  | [azure-speech](/en/plugins/reference/azure-speech)           | Included in OpenClaw                                                    |
| `bytedance`     | [volcengine](/en/plugins/reference/volcengine)               | [Install separately](/en/plugins/reference/volcengine#distribution)        |
| `clawrouter`    | [clawrouter](/en/plugins/reference/clawrouter)               | Included in OpenClaw                                                    |
| `cli`           | [tts-local-cli](/en/plugins/reference/tts-local-cli)         | Included in OpenClaw                                                    |
| `deepinfra`     | [deepinfra](/en/plugins/reference/deepinfra)                 | [Install separately](/en/plugins/reference/deepinfra#distribution)         |
| `doubao`        | [volcengine](/en/plugins/reference/volcengine)               | [Install separately](/en/plugins/reference/volcengine#distribution)        |
| `edge`          | [microsoft](/en/plugins/reference/microsoft)                 | Included in OpenClaw                                                    |
| `elevenlabs`    | [elevenlabs](/en/plugins/reference/elevenlabs)               | Included in OpenClaw                                                    |
| `fish-audio`    | [fish-audio-speech](/en/plugins/reference/fish-audio-speech) | [Install separately](/en/plugins/reference/fish-audio-speech#distribution) |
| `google`        | [google](/en/plugins/reference/google)                       | Included in OpenClaw                                                    |
| `gradium`       | [gradium](/en/plugins/reference/gradium)                     | [Install separately](/en/plugins/reference/gradium#distribution)           |
| `inworld`       | [inworld](/en/plugins/reference/inworld)                     | [Install separately](/en/plugins/reference/inworld#distribution)           |
| `microsoft`     | [microsoft](/en/plugins/reference/microsoft)                 | Included in OpenClaw                                                    |
| `mimo`          | [xiaomi](/en/plugins/reference/xiaomi)                       | [Install separately](/en/plugins/reference/xiaomi#distribution)            |
| `minimax`       | [minimax](/en/plugins/reference/minimax)                     | Included in OpenClaw                                                    |
| `openai`        | [openai](/en/plugins/reference/openai)                       | Included in OpenClaw                                                    |
| `openrouter`    | [openrouter](/en/plugins/reference/openrouter)               | Included in OpenClaw                                                    |
| `tts-local-cli` | [tts-local-cli](/en/plugins/reference/tts-local-cli)         | Included in OpenClaw                                                    |
| `volcengine`    | [volcengine](/en/plugins/reference/volcengine)               | [Install separately](/en/plugins/reference/volcengine#distribution)        |
| `vydra`         | [vydra](/en/plugins/reference/vydra)                         | [Install separately](/en/plugins/reference/vydra#distribution)             |
| `xai`           | [xai](/en/plugins/reference/xai)                             | Included in OpenClaw                                                    |
| `xiaomi`        | [xiaomi](/en/plugins/reference/xiaomi)                       | [Install separately](/en/plugins/reference/xiaomi#distribution)            |

{/* openclaw-plugin-inventory:speech-end */}

Setup differs by provider. See the linked plugin reference and
[TTS configuration](/en/tools/tts/configuration).

If several providers are configured, the others are fallbacks for the selected one.
Auto-summary uses `summaryModel` (or `agents.defaults.model.primary`), so that model's
provider also needs working credentials.

<Warning>
The **Microsoft** provider uses Microsoft Edge's public online speech service via
`node-edge-tts`. It has no published SLA or quota, so treat it as best-effort. If you
restrict outbound hosts, allow `api.msedgeservices.com` and
`speech.platform.bing.com`. Use the provider id `microsoft`; `openclaw doctor --fix`
rewrites the legacy id `edge`.
</Warning>
