<div align="center">

# 🚀 LLMGate — 更便宜的 AI API，比官方便宜最高 96%

### 一个 API Key 调用 Claude、GPT、Gemini、DeepSeek、Kimi、GLM、Grok、Qwen 等 50+ 个 AI 模型。

包含免费试用额度。支持 VND 或 USDT 充值。无需国际信用卡。

[![最高省 96%](https://img.shields.io/badge/最高省-96%25-22c55e?style=for-the-badge)](https://llmgate.app/models)
[![50+ 模型](https://img.shields.io/badge/模型-50%2B-3b82f6?style=for-the-badge)](https://llmgate.app/models)
[![OpenAI 兼容](https://img.shields.io/badge/OpenAI-兼容-111827?style=for-the-badge)](https://llmgate.app/faq)

**🌐 语言：** [Tiếng Việt](README.md) · [English](README.en.md) · **简体中文**

[🌐 官网](https://llmgate.app) · [🎁 免费试用](https://llmgate.app/register) · [💰 价格](https://llmgate.app/pricing) · [📚 模型列表](https://llmgate.app/models)

</div>

---

## 🎁 免费试用 — 无需信用卡

使用 Gmail 注册的新账号，在完成邮箱验证并首次登录后，可获得 **1–5 credit 试用额度（最高 5,000 ₫）**。无需充值，无需国际信用卡，不会自动扣费。额度用完后即停止，想继续使用只需充值。

> 仅限使用 `@gmail.com` 注册的新账号，每人一次。企业邮箱 / Google Workspace 不适用。

## 💸 更便宜，最高省 96%

- **按实际使用的 token 计费** — 无基础费，无需强制月付套餐，无合约。
- **远低于官方标价** — 许多模型只需官方价格的 **4%–31%**（最高省 96%）。
- **公开价格表** — 每个模型价格清晰列出，同时显示官方参考价和节省比例。
- **Prompt 缓存更便宜** — 支持的模型读取缓存仅需输入价的 10%。
- **灵活充值** — 支持 VietQR（VND）或 USDT/USDC，汇率按 Vietcombank 计算，价格页实时显示。
- **预付（PAYG）额度永不过期。**
- **月付套餐更省** — 详情见[价格页](https://llmgate.app/pricing)。

## 💰 参考价格与降幅（USD / 1M tokens）

| 模型 | LLMGate（输入 → 输出） | 官方价格 | 降幅 |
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

*参考价格更新于 2026-12-28，按当前汇率由 credit 换算；降幅按输入与输出价格平均计算。完整 50+ 模型的实时价格及 VND 换算请查看 [llmgate.app/models](https://llmgate.app/models)。*

## 🔧 一个 Key，全部模型

| 提供商 | 代表模型 |
|---|---|
| **Anthropic Claude** | Claude Opus 5.5 · Sonnet 5.5 · Haiku 4.5 · Fable 5 |
| **OpenAI GPT** | GPT-6 Astra · GPT-6.1 Terra · GPT-6 Luna · GPT Image 2.6 |
| **Google Gemini** | Gemini 4 Hydrogen · Gemini 3.5 Flash Lite |
| **DeepSeek** | DeepSeek V4.1 Flash · V4 Pro · V3.2 |
| **Moonshot Kimi** | Kimi K3.1 Pro · Kimi K3 · Kimi K3.2 Flash |
| **xAI Grok** | Grok 4.7 · Grok 4.6 · Grok 4.5 |
| **智谱 GLM** | GLM-5.4 · GLM-5.3 Flash · GLM-5 |
| **阿里 Qwen** | Qwen4 Max · Qwen3 Coder Next |
| **MiniMax** | MiniMax-M4 · M3.1 Flash · M2.5 |
| **其他** | Hy4.1 Flash · Step 5 等 |

👉 查看 **50+ 模型**的完整列表、实时价格和运行状态：https://llmgate.app/models

## 🚀 三步开始使用

1. **注册** [llmgate.app/register](https://llmgate.app/register) — 使用 Gmail 注册可获得试用额度。
2. **在控制台创建 API Key**。
3. **修改 Base URL** 即可调用模型。

```bash
curl https://llmgate.app/v1/chat/completions \
  -H "Authorization: Bearer sk-llmgate-..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "你好，LLMGate！"}]
  }'
```

或使用 OpenAI Python SDK：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://llmgate.app/v1",
    api_key="sk-llmgate-...",
)

response = client.chat.completions.create(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": "你好，LLMGate！"}],
)
print(response.choices[0].message.content)
```

- **OpenAI 兼容：** 将 `base_url` 改为 `https://llmgate.app/v1`（美国区域可用 `https://us.llmgate.app/v1`），现有 SDK/工具（LangChain、Cursor、Cline 等）无需修改。
- **Anthropic：** 设置 `ANTHROPIC_BASE_URL=https://llmgate.app`。
- **Gemini 原生：** 调用 `/v1beta/models/{model}:generateContent`。

## ⚡ 稳定性与运维

- 运行于 **Cloudflare Workers** — 全球边缘节点，低延迟。
- **自动重试、Key 轮换和通道故障切换**，上游异常时自动恢复。
- **逐请求日志、token 和费用统计**，在控制台一览无余。
- **24 小时模型可用率**和热门模型排行榜。
- **在线客服聊天**，每个页面均可用，无需账号。

## ❓ 常见问题

**试用真的免费吗？**
是的。使用 `@gmail.com` 注册的新账号，完成邮箱验证并首次登录后即可获得 1–5 credit（最高 5,000 ₫）。无需充值或绑定银行卡。

**价格真的比官方低吗？**
是的。许多模型最高可比官方标价低 96%；每个模型都会显示 LLMGate 价格、官方价格及节省比例，详情见 [llmgate.app/models](https://llmgate.app/models)。

**需要国际信用卡吗？**
不需要。支持 VietQR（VND）或 USDT/USDC 充值。

**额度会过期吗？**
预付（PAYG）额度永不过期。活动或套餐额度可能有独立有效期，发放时会明确说明。

**现有的 SDK/工具能用吗？**
可以。兼容 OpenAI Chat Completions、Anthropic Messages 和 Gemini 原生接口，只需更换 Base URL 和 API Key。

## 🔗 链接

| | |
|---|---|
| 🌐 官网 | https://llmgate.app |
| 🎁 注册 & 免费试用 | https://llmgate.app/register |
| 💰 价格 | https://llmgate.app/pricing |
| 📚 模型列表 | https://llmgate.app/models |
| 🏆 排行榜 | https://llmgate.app/leaderboard |
| ❓ 常见问题 | https://llmgate.app/faq |
| 📄 服务条款 | https://llmgate.app/legal/terms-of-service |
| 🔒 隐私政策 | https://llmgate.app/legal/privacy-policy |

---

<div align="center">

**🎁 立即免费开始 — 包含试用额度，无需信用卡。**

[![立即免费试用](https://img.shields.io/badge/立即免费试用-llmgate.app-22c55e?style=for-the-badge)](https://llmgate.app/register)

<sub>产品名称和徽标归各自所有者所有。价格和模型列表可能变动，请以 llmgate.app 最新信息为准。</sub>

</div>
