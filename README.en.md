<div align="center">

# 🚀 LLMGate — Cheaper AI API, up to 96% off official prices

### One API key for Claude, GPT, Gemini, DeepSeek, Kimi, GLM, Grok, Qwen and 50+ AI models.

Free trial credits included. Top up with VND or USDT. No international card needed.

[![Up to 96% off](https://img.shields.io/badge/Save%20up%20to-96%25-22c55e?style=for-the-badge)](https://llmgate.app/models)
[![50+ models](https://img.shields.io/badge/Models-50%2B-3b82f6?style=for-the-badge)](https://llmgate.app/models)
[![OpenAI compatible](https://img.shields.io/badge/OpenAI-Compatible-111827?style=for-the-badge)](https://llmgate.app/faq)

**🌐 Language:** [Tiếng Việt](README.md) · **English** · [简体中文](README.zh-CN.md)

[🌐 Website](https://llmgate.app) · [🎁 Free trial](https://llmgate.app/register) · [💰 Pricing](https://llmgate.app/pricing) · [📚 Models](https://llmgate.app/models)

</div>

---

## 🎁 Free trial — no card required

New accounts registered with Gmail get **1–5 trial credits (up to 5,000 ₫)** after email verification and first sign-in. No top-up, no international card, no auto-charge. When the credit runs out, usage stops — top up only if you want to keep going.

> For new accounts registered with `@gmail.com`, one per person. Not available for company or Google Workspace addresses.

## 💸 Cheaper prices, up to 96% off

- **Pay for tokens actually used** — no base fee, no mandatory monthly plan, no commitment.
- **Far below official list prices** — many models cost just **4%–31%** of the official rate (up to 96% off).
- **Public price list** — every model shows its rate beside the official price and the exact saving.
- **Cheaper prompt cache** — cache reads start at 10% of the input price on supported models.
- **Flexible top-ups** — VietQR (VND) or USDT/USDC, using the Vietcombank rate shown on the pricing page.
- **Prepaid (PAYG) credit never expires.**
- **Monthly plans save more** — see the [pricing page](https://llmgate.app/pricing).

## 💰 Sample prices and savings (USD / 1M tokens)

| Model | LLMGate (input → output) | Official price | Saving |
|---|---:|---:|---:|
| Claude Sonnet 5.5 | $0.078 → $0.389 | $2 → $10 | **96%** |
| Claude Opus 5.5 | $0.156 → $0.779 | $4 → $20 | **96%** |
| Claude Haiku 4.5 | $0.039 → $0.195 | $1 → $5 | **96%** |
| GPT-6.1 Terra | $0.039 → $0.195 | $1 → $5 | **96%** |
| Grok 4.5 | $0.078 → $0.234 | $2 → $6 | **96%** |
| Kimi K3.1 Pro | $0.156 → $0.779 | $2 → $10 | **92%** |
| DeepSeek V4.1 Flash | $0.023 → $0.093 | $0.15 → $0.60 | **84%** |
| Gemini 3.5 Flash Lite | $0.068 → $0.584 | $0.30 → $2.50 | **77%** |
| GPT-6 Luna | $0.031 → $0.156 | $0.10 → $0.50 | **69%** |

*Reference prices as of 2026-12-28, converted from credits at the current rate; savings averaged across input and output prices. See live prices and VND conversion for all 50+ models at [llmgate.app/models](https://llmgate.app/models).*

## 🔧 One key, every model

| Provider | Featured models |
|---|---|
| **Anthropic Claude** | Claude Opus 5.5 · Sonnet 5.5 · Haiku 4.5 · Fable 5 |
| **OpenAI GPT** | GPT-6 Astra · GPT-6.1 Terra · GPT-6 Luna · GPT Image 2.6 |
| **Google Gemini** | Gemini 4 Hydrogen · Gemini 3.5 Flash Lite |
| **DeepSeek** | DeepSeek V4.1 Flash · V4 Pro · V3.2 |
| **Moonshot Kimi** | Kimi K3.1 Pro · Kimi K3 · Kimi K3.2 Flash |
| **xAI Grok** | Grok 4.7 · Grok 4.6 · Grok 4.5 |
| **Zhipu GLM** | GLM-5.4 · GLM-5.3 Flash · GLM-5 |
| **Alibaba Qwen** | Qwen4 Max · Qwen3 Coder Next |
| **MiniMax** | MiniMax-M4 · M3.1 Flash · M2.5 |
| **Others** | Hy4.1 Flash · Step 5 · and more |

👉 Full catalog of **50+ models** with live prices and status: https://llmgate.app/models

## 🚀 Start in 3 steps

1. **Sign up** at [llmgate.app/register](https://llmgate.app/register) — use Gmail to get trial credits.
2. **Create an API key** in the dashboard.
3. **Change the base URL** in your SDK/tool and call any model.

```bash
curl https://llmgate.app/v1/chat/completions \
  -H "Authorization: Bearer sk-llmgate-..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "Hello LLMGate!"}]
  }'
```

Or use the OpenAI Python SDK:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://llmgate.app/v1",
    api_key="sk-llmgate-...",
)

response = client.chat.completions.create(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": "Hello LLMGate!"}],
)
print(response.choices[0].message.content)
```

- **OpenAI-compatible:** set `base_url` to `https://llmgate.app/v1` (or `https://us.llmgate.app/v1` for the US region), keep your existing SDK/tool (LangChain, Cursor, Cline, ...).
- **Anthropic:** set `ANTHROPIC_BASE_URL=https://llmgate.app`.
- **Gemini native:** use `/v1beta/models/{model}:generateContent`.

## ⚡ Reliability and operations

- Runs on **Cloudflare Workers** — global edge, low latency.
- **Automatic retry, key rotation and channel failover** on upstream errors.
- **Per-request logs, token and cost stats** in the dashboard.
- **24-hour model uptime** and a public leaderboard of the most-used models.
- **Live support chat** on every page — no account needed.

## ❓ FAQ

**Is the trial really free?**
Yes. New accounts registered with `@gmail.com`, verified and signed in for the first time, receive 1–5 credits (up to 5,000 ₫). No top-up or card needed.

**Are prices really lower than official?**
Yes. Many models are up to 96% below official list prices; each model shows the LLMGate price, the official price and the saving at [llmgate.app/models](https://llmgate.app/models).

**Do I need an international card?**
No. Top up with VietQR (VND) or USDT/USDC.

**Do credits expire?**
Prepaid (PAYG) credits never expire. Promotional or plan credits may carry their own expiry, stated when granted.

**Will my current SDK/tool work?**
Yes. Compatible with OpenAI Chat Completions, Anthropic Messages and Gemini native. Just change the base URL and API key.

## 🔗 Links

| | |
|---|---|
| 🌐 Website | https://llmgate.app |
| 🎁 Sign up & free trial | https://llmgate.app/register |
| 💰 Pricing | https://llmgate.app/pricing |
| 📚 Models | https://llmgate.app/models |
| 🏆 Leaderboard | https://llmgate.app/leaderboard |
| ❓ FAQ | https://llmgate.app/faq |
| 📄 Terms of Service | https://llmgate.app/legal/terms-of-service |
| 🔒 Privacy Policy | https://llmgate.app/legal/privacy-policy |

---

<div align="center">

**🎁 Start free today — trial credits included, no card required.**

[![Start free trial](https://img.shields.io/badge/Start%20free%20trial-llmgate.app-22c55e?style=for-the-badge)](https://llmgate.app/register)

<sub>Product names and logos are trademarks of their respective owners. Prices and model availability may change; see current details at llmgate.app.</sub>

</div>
