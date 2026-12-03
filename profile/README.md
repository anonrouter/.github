<div align="center">
  <a href="https://anonrouter.ai">
    <img src="./assets/gh-banner-new.png" alt="AnonRouter" width="100%">
  </a>
</div>

<h1 align="center">Private AI for apps and agents</h1>

<p align="center">
  Access 400+ models through one OpenAI-compatible API. Connect your existing tools or build with the OpenAI SDK you already use.
</p>

<p align="center"><strong>No prompt logs. Hardware-protected routing.</strong></p>

<p align="center">
  <a href="https://anonrouter.ai/home/api-keys">Get an API key</a> ·
  <a href="https://anonrouter.ai/models">400+ models</a> ·
  <a href="https://docs.anonrouter.ai/integrations">Connect your app</a> ·
  <a href="https://docs.anonrouter.ai/quickstart">Quickstart</a> ·
  <a href="https://discord.gg/3b4pum2Rg7">Discord</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/anonrouter/.github/main/profile/assets/feature-cards.svg?v=7" alt="400+ models; one API; no prompt logs; hardware-protected routing" width="100%">
</p>

Every inference request passes through our router on protected Intel TDX hardware. The host cannot inspect the protected memory handling your prompts. Our [prompt-handling and routing code is open source](https://github.com/anonrouter/confidential-content-plane).

Create an account without an email address, choose a model, and connect with an API key. AnonRouter never stores your prompts or responses. Model-provider privacy guarantees are labeled per route in the [catalog](https://anonrouter.ai/models).

## Quickstart

Install `openai` and set `ANONROUTER_API_KEY` to your AnonRouter inference key. OpenAI-compatible access is enabled by default on new dashboard keys.

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ANONROUTER_API_KEY"],
    base_url="https://api.anonrouter.ai/v1",
    max_retries=0,
)

response = client.chat.completions.create(
    model="deepseek/deepseek-v4.1-flash-uncensored",
    max_completion_tokens=256,
    messages=[{"role": "user", "content": "Hello from AnonRouter"}],
)

print(response.choices[0].message.content)
```

Choose a model from the [catalog](https://anonrouter.ai/models). See the [quickstart](https://docs.anonrouter.ai/quickstart) for TypeScript, streaming, and next steps.

## Integrations

[Hermes Agent](https://docs.anonrouter.ai/hermes-agent) · [OpenCode](https://docs.anonrouter.ai/opencode) · [Open WebUI](https://docs.anonrouter.ai/open-webui) · [LibreChat](https://docs.anonrouter.ai/librechat) · [SillyTavern](https://docs.anonrouter.ai/sillytavern) · [Jan Desktop](https://docs.anonrouter.ai/jan-desktop)

[View all setup guides →](https://docs.anonrouter.ai/integrations)

You can also use [Chat](https://anonrouter.ai/chat) and [Studio](https://anonrouter.ai/studio) directly on AnonRouter.

## Open source

| Project | What it does |
| --- | --- |
| [Hermes plugin](https://github.com/anonrouter/hermes-anonrouter-plugin) | Connect Hermes Agent to AnonRouter and discover agent-capable models. |
| [AnonRouter SDKs](https://github.com/anonrouter/anonrouter-sdk) | Clients and tools for confidential inference, route verification, and encrypted requests. |
| [Confidential content plane](https://github.com/anonrouter/confidential-content-plane) | The code that handles prompts and routes requests inside the protected hardware. |

## Advanced privacy

API-key access works with ordinary OpenAI-compatible clients. For applications with additional requirements, AnonRouter also offers [private tickets](https://docs.anonrouter.ai/private-ticket-flow), [hardware verification and encrypted inference](https://docs.anonrouter.ai/tee-verification), and [provider routing controls](https://docs.anonrouter.ai/provider-routing).

[Read how privacy works →](https://docs.anonrouter.ai/privacy)

---

[Website](https://anonrouter.ai) · [Documentation](https://docs.anonrouter.ai) · [Discord](https://discord.gg/3b4pum2Rg7) · [X](https://x.com/Anonrouterai) · [Contact](mailto:contact@anonrouter.ai)
