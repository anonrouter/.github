<div align="center">
  <a href="https://anonrouter.ai">
    <img src="https://anonrouter.ai/anonrouter-social.jpg" alt="AnonRouter" width="100%">
  </a>
</div>

<h1 align="center">The Private AI Router</h1>

<p align="center">
  Access 300+ AI models through one OpenAI-compatible API, with route-level privacy labels and controls that keep you in charge of where each request can go.
</p>

<p align="center"><strong>No prompt logs. No training on your content.</strong></p>

<p align="center">
  <a href="https://anonrouter.ai"><img alt="Website" src="https://img.shields.io/badge/Website-anonrouter.ai-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai"><img alt="Documentation" src="https://img.shields.io/badge/Documentation-Read_the_docs-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://anonrouter.ai/models"><img alt="Model catalog" src="https://img.shields.io/badge/Model_catalog-300%2B_models-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://discord.gg/3b4pum2Rg7"><img alt="Discord" src="https://img.shields.io/badge/Community-Discord-5865F2?style=for-the-badge&amp;labelColor=111113&amp;logo=discord&amp;logoColor=white"></a>
  <a href="https://github.com/orgs/anonrouter/repositories"><img alt="GitHub repositories" src="https://img.shields.io/badge/GitHub-Repositories-303136?style=for-the-badge&amp;labelColor=111113&amp;logo=github&amp;logoColor=white"></a>
</p>

<img src="./assets/feature-cards.svg?v=4" alt="300+ models; no prompt logs; no training on your content; OpenAI-compatible API" width="100%">

## One endpoint. Familiar tools.

For a [compatibility-enabled inference key](https://docs.anonrouter.ai/compatibility), switching an OpenAI client starts with the base URL:

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ANONROUTER_API_KEY"],
    base_url="https://api.anonrouter.ai/v1",
)

response = client.chat.completions.create(
    model="/auto",
    messages=[{"role": "user", "content": "Route this privately."}],
)

print(response.choices[0].message.content)
```

AnonRouter implements a deliberate OpenAI-compatible API surface rather than claiming every OpenAI endpoint. For the preferred production privacy split—where the content relay receives a short-lived ticket instead of your stable API key—start with the [ticketed quickstart](https://docs.anonrouter.ai/quickstart).

## Why AnonRouter

- **Privacy-aware routing.** Every route is labeled **Anonymous**, **Private**, **TEE**, or **E2EE**, so you can choose a model and provider that match your requirements before sending a request.
- **No durable payload storage.** AnonRouter's gateway does not write prompts, responses, system prompts, tool arguments, or provider payloads to disk; billing settles from usage metadata.
- **No silent privacy downgrade.** `/auto` stays inside the privacy boundary you allow and fails closed when no eligible route is available.
- **Private accounts.** Create an account without an email address and recover it with a recovery phrase.
- **Broad model access.** Use one catalog and one API key across 300+ models, then pin providers or control order, exclusions, fallbacks, price, and minimum privacy.
- **Familiar API surface.** Use OpenAI-compatible Chat Completions, embeddings, image generation, and speech endpoints where supported.

Read the [privacy model](https://docs.anonrouter.ai/privacy), explore [routing controls](https://docs.anonrouter.ai/routing), or browse the live [model catalog](https://anonrouter.ai/models).

## Popular integrations

First-party setup guides are available for widely used OpenAI-compatible applications:

<p>
  <a href="https://docs.anonrouter.ai/opencode"><img alt="OpenCode setup guide" src="https://img.shields.io/badge/OpenCode-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai/hermes-agent"><img alt="Hermes Agent setup guide" src="https://img.shields.io/badge/Hermes_Agent-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai/open-webui"><img alt="Open WebUI setup guide" src="https://img.shields.io/badge/Open_WebUI-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai/librechat"><img alt="LibreChat setup guide" src="https://img.shields.io/badge/LibreChat-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai/sillytavern"><img alt="SillyTavern setup guide" src="https://img.shields.io/badge/SillyTavern-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
  <a href="https://docs.anonrouter.ai/jan-desktop"><img alt="Jan Desktop setup guide" src="https://img.shields.io/badge/Jan_Desktop-Setup_guide-303136?style=for-the-badge&amp;labelColor=111113"></a>
</p>

[View every integration guide →](https://docs.anonrouter.ai/integrations)

## Open source at AnonRouter

Public SDKs, examples, and integration projects will be highlighted here as they ship. Follow the organization or [browse all repositories](https://github.com/orgs/anonrouter/repositories) for the latest releases.

<!-- Replace the note above with a compact repository table as public projects launch. -->

---

<p align="center">
  <a href="mailto:contact@anonrouter.ai">contact@anonrouter.ai</a>
  · <a href="https://anonrouter.ai/privacy">Privacy</a>
  · <a href="https://anonrouter.ai/security">Security</a>
  · <a href="https://x.com/Anonrouterai">X</a>
</p>

<p align="center"><sub>Private AI infrastructure that forgets by design.</sub></p>
