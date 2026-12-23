---
summary: "Model providers (LLMs) supported by OpenClaw"
read_when:
  - You want to choose a model provider
  - You want quick setup examples for LLM auth + model selection
title: "Model provider quickstart"
---

Pick a provider, authenticate, then set the default model as `provider/model`.

## Quick start (two steps)

1. Authenticate with the provider (usually via `openclaw onboard`).
2. Set the default model:

```json5
{
  agents: { defaults: { model: { primary: "anthropic/claude-opus-4-6" } } },
}
```

## Supported providers (starter set)

- [Abliteration](/en/providers/abliteration)
- [Alibaba Model Studio](/en/providers/alibaba)
- [Amazon Bedrock](/en/providers/bedrock)
- [Anthropic (API + Claude CLI)](/en/providers/anthropic)
- [Baseten (Inkling + Model APIs)](/en/providers/baseten)
- [BytePlus (International)](/en/concepts/model-providers#byteplus-international)
- [Chutes](/en/providers/chutes)
- [Cloudflare AI Gateway](/en/providers/cloudflare-ai-gateway)
- [Cohere](/en/providers/cohere)
- [ComfyUI](/en/providers/comfy)
- [DeepInfra](/en/providers/deepinfra)
- [fal](/en/providers/fal)
- [Fireworks](/en/providers/fireworks)
- [Kie AI](/en/providers/kie)
- [MiniMax](/en/providers/minimax)
- [Mistral](/en/providers/mistral)
- [Moonshot AI (Kimi + Kimi Coding)](/en/providers/moonshot)
- [NovitaAI](/en/providers/novita)
- [omp pass](/en/providers/stencil)
- [OpenAI (API + Codex)](/en/providers/openai)
- [OpenCode (Zen + Go)](/en/providers/opencode)
- [OpenRouter](/en/providers/openrouter)
- [Particle](/en/providers/particle)
- [Qianfan](/en/providers/qianfan)
- [Qwen](/en/providers/qwen)
- [Requesty](/en/providers/requesty)
- [Runway](/en/providers/runway)
- [StepFun](/en/providers/stepfun)
- [Synthetic](/en/providers/synthetic)
- [Telnyx (AI inference)](/en/providers/telnyx)
- [Venice (Venice AI)](/en/providers/venice)
- [Vercel AI Gateway](/en/providers/vercel-ai-gateway)
- [xAI](/en/providers/xai)
- [Z.AI (GLM)](/en/providers/zai)

For the full provider catalog and advanced configuration, see
[Provider directory](/en/providers/index) and [Model providers](/en/concepts/model-providers).

<a id="additional-bundled-provider-variants" />

## Additional provider variants

- `anthropic-vertex` - install `@openclaw/anthropic-vertex-provider` for implicit Anthropic on Google Vertex support. That support applies when Vertex credentials are available. There is no separate onboarding auth choice.
- `copilot-proxy` - local VS Code Copilot Proxy bridge. Use `openclaw onboard --auth-choice copilot-proxy`.
- `google-gemini-cli` - optional explicit runtime for standard `google/*` models. It requires a local `gemini` install and a supported Gemini API key profile. New Gemini CLI or Antigravity OAuth setup is not offered.

## Related

- [Provider directory](/en/providers/index)
- [Model selection](/en/concepts/model-providers)
- [Model failover](/en/concepts/model-failover)
- [Models CLI](/en/cli/models)
