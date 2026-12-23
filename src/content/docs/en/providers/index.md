---
summary: "Model providers (LLMs) supported by OpenClaw"
read_when:
  - You want to choose a model provider
  - You need a quick overview of supported LLM backends
title: "Provider directory"
---

OpenClaw can use many LLM providers. Pick a provider, authenticate, then set the
default model as `provider/model`.

Looking for chat channel docs (WhatsApp/Telegram/Discord/Slack/Mattermost (plugin)/etc.)? See [Channels](/en/channels).

## Quick start

1. Authenticate with the provider (usually via `openclaw onboard`).
2. Set the default model:

```json5
{
  agents: { defaults: { model: { primary: "anthropic/claude-opus-4-6" } } },
}
```

Hosted providers with an OpenAI-compatible API share one setup flow: see
[OpenAI-compatible providers](/en/providers/openai-compatible).

## Provider docs

- [Abliteration](/en/providers/abliteration)
- [Alibaba Model Studio](/en/providers/alibaba)
- [Amazon Bedrock](/en/providers/bedrock)
- [Amazon Bedrock Mantle](/en/providers/bedrock-mantle)
- [Anthropic (API + Claude CLI)](/en/providers/anthropic)
- [Arcee AI (Trinity models)](/en/providers/arcee)
- [Architect Inference](/en/providers/architect-inference)
- [Azure Speech](/en/providers/azure-speech)
- [Baseten (Inkling + Model APIs)](/en/providers/baseten)
- [BytePlus (International)](/en/concepts/model-providers#byteplus-international)
- [Cerebras](/en/providers/cerebras)
- [Chutes](/en/providers/chutes)
- [ClawRouter (managed multi-provider routing)](/en/providers/clawrouter)
- [Cloudflare AI Gateway](/en/providers/cloudflare-ai-gateway)
- [Cohere](/en/providers/cohere)
- [ComfyUI](/en/providers/comfy)
- [DeepSeek](/en/providers/deepseek)
- [ds4 (local DeepSeek V4)](/en/providers/ds4)
- [ElevenLabs](/en/providers/elevenlabs)
- [fal](/en/providers/fal)
- [Featherless AI](/en/providers/featherless)
- [Fireworks](/en/providers/fireworks)
- [GitHub Copilot](/en/providers/github-copilot)
- [GMI Cloud](/en/providers/gmi)
- [Google (Gemini)](/en/providers/google)
- [Google AI Ultra plan](/en/providers/google-ai-ultra-plan)
- [Gradium](/en/providers/gradium)
- [Groq (LPU inference)](/en/providers/groq)
- [Hugging Face (Inference)](/en/providers/huggingface)
- [Kie AI](/en/providers/kie)
- [Kilocode](/en/providers/kilocode)
- [Levanto Sage (typed decisions, not chat)](/en/providers/levanto)
- [Liquid AI (Decision models)](/en/providers/liquid-ai)
- [LiteLLM (unified gateway)](/en/providers/litellm)
- [Llama (llama.cpp's desktop app)](/en/providers/llama)
- [llama.cpp (managed or existing server)](/en/plugins/llama-cpp)
- [llmman (local + hybrid local/hosted models)](/en/providers/llmman)
- [LM Studio (local models)](/en/providers/lmstudio)
- [LongCat](/en/providers/longcat)
- [MiniMax](/en/providers/minimax)
- [Mistral](/en/providers/mistral)
- [Moonshot AI (Kimi + Kimi Coding)](/en/providers/moonshot)
- [Neon AI Gateway](/en/providers/neon)
- [NovitaAI](/en/providers/novita)
- [NVIDIA](/en/providers/nvidia)
- [Ollama (cloud + local models)](/en/providers/ollama)
- [Ollama Cloud](/en/providers/ollama-cloud)
- [oMLX (local Apple Silicon models)](/en/providers/omlx)
- [omp pass](/en/providers/stencil)
- [OpenAI (API + Codex)](/en/providers/openai)
- [OpenCode](/en/providers/opencode)
- [OpenCode Go](/en/providers/opencode-go)
- [OpenRouter](/en/providers/openrouter)
- [Particle](/en/providers/particle)
- [Perplexity (web search)](/en/providers/perplexity-provider)
- [Poolside (Laguna)](/en/providers/poolside)
- [Qianfan](/en/providers/qianfan)
- [Qwen Cloud](/en/providers/qwen)
- [Radius](/en/providers/radius)
- [Requesty (unified router)](/en/providers/requesty)
- [Rerank (any /rerank endpoint as a Decision model)](/en/providers/rerank)
- [Runway](/en/providers/runway)
- [SenseAudio](/en/providers/senseaudio)
- [SGLang (local models)](/en/providers/sglang)
- [StepFun](/en/providers/stepfun)
- [Synthetic](/en/providers/synthetic)
- [Telnyx (AI inference)](/en/providers/telnyx)
- [Tencent Cloud (TokenHub / TokenPlan)](/en/providers/tencent)
- [Together AI](/en/providers/together)
- [Venice (Venice AI, privacy-focused)](/en/providers/venice)
- [Vercel AI Gateway](/en/providers/vercel-ai-gateway)
- [vLLM (local models)](/en/providers/vllm)
- [Volcengine (Doubao)](/en/providers/volcengine)
- [Vydra](/en/providers/vydra)
- [xAI](/en/providers/xai)
- [Xiaomi](/en/providers/xiaomi)
- [Z.AI (GLM)](/en/providers/zai)

## Shared overview pages

- [Additional provider variants](/en/providers/models#additional-provider-variants) - Anthropic Vertex, Copilot Proxy, and the optional Gemini CLI runtime
- [Image Generation](/en/tools/image-generation) - Shared `image_generate` tool, provider selection, and failover
- [Music Generation](/en/tools/music-generation) - Shared `music_generate` tool, provider selection, and failover
- [Video Generation](/en/tools/video-generation) - Shared `video_generate` tool, provider selection, and failover

## Transcription providers

- [Deepgram (audio transcription)](/en/providers/deepgram)
- [ElevenLabs](/en/providers/elevenlabs#speech-to-text)
- [Mistral](/en/providers/mistral#audio-transcription-voxtral)
- [OpenAI](/en/providers/openai)
- [SenseAudio](/en/providers/senseaudio)
- [xAI](/en/providers/xai)

## Community tools

- [Claude Max API Proxy](/en/providers/claude-max-api-proxy) - Community proxy for Claude subscription credentials (verify Anthropic policy/terms before use)

For the full provider catalog (xAI, Groq, Mistral, etc.) and advanced configuration,
see [Model providers](/en/concepts/model-providers).
