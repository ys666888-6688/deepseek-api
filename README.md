# DeepSeek V4 Pro — API Access for International Developers

> **GPT-4o level AI at 1/5 the price. No Chinese phone number required.**

[![Model](https://img.shields.io/badge/Model-DeepSeek%20V4%20Pro-4B32C3?style=flat-square&logo=deepseek)](https://deepseek.com)
[![API](https://img.shields.io/badge/API-OpenAI%20Compatible-10A37F?style=flat-square&logo=openai)](https://platform.openai.com/docs/api-reference)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Coming%20Soon-orange?style=flat-square)]()

![Social Preview](assets/social-preview.png)

---

## The Problem

DeepSeek V4 Pro rivals GPT-4o and Claude 3.5 Sonnet — at **1/5 the cost**. But if you're outside China, you can't access it:

| Hurdle | Reality |
|--------|---------|
| 🔐 Registration | Requires Chinese phone number |
| 💳 Payment | Alipay / WeChat Pay only |
| 🌐 Access | Traffic through China, often blocked |
| 📖 Documentation | Chinese-only, no SDK examples |
| 📉 Stability | Frequent timeouts, DDoS disruptions |

**64 comments on DeepSeek's GitHub issue #288 — developers from Spain, UK, Germany, India, USA all stuck.** The demand is real.

---

## Our Solution

**One-click DeepSeek V4 Pro API access for the rest of the world.**

```
Choose a plan → Pay with card/PayPal → Get API key → Start coding in 3 minutes
```

OpenAI-compatible API. Drop-in replacement. Same SDKs you already use.

---

## Plans

### DeepSeek V4 Pro (GPT-4o class)

| | 🚀 Starter | 🛠️ Builder | 🏗️ Launch |
|---|:--:|:--:|:--:|
| **Price** | **$9** | **$29** | **$79** |
| **Tokens** | 10 Million | 40 Million | 120 Million |
| **API Keys** | 1 | 2 | 5 |
| **Rate Limit** | 60 req/min | 200 req/min | 1000 req/min |
| **Support** | Email (48h) | Discord Priority | Discord + Slack |

**All plans include:**
- ✅ OpenAI-compatible API endpoint (drop-in replacement)
- ✅ Automatic API key delivery on purchase
- ✅ English documentation & code examples
- ✅ European server (low latency for US/EU)
- ✅ No phone number, no Alipay, no nonsense

---

## Quick Start

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-key-here",
    base_url="https://api.deepseekapi.com/v1"
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "Explain quantum computing in simple terms"}]
)

print(response.choices[0].message.content)
```

---

## Why DeepSeek V4 Pro?

| Benchmark | DeepSeek V4 Pro | GPT-4o | Claude 3.5 |
|-----------|:---:|:---:|:---:|
| MMLU-Pro | 86.1 | 85.7 | 83.2 |
| MATH-500 | 95.4 | 90.5 | 88.7 |
| LiveCodeBench | 74.3 | 72.1 | 70.8 |
| **Price/M tok** | **$0.90** | $15.00 | $15.00 |

**Same class. 1/17th the price.** Source: [Artificial Analysis](https://artificialanalysis.ai)

---

## 🚀 Get Early Access

We're launching in test mode soon. First 50 signups get **launch pricing locked in forever**.

### Three ways to join:

1. 📧 **Email** → [deepseekapi@proton.me](mailto:deepseekapi@proton.me?subject=Waitlist%3A%20Early%20Access&body=Plan%3A%20%5BStarter%20%2F%20Builder%20%2F%20Launch%5D%0AUse%20case%3A%20%5Bbrief%20description%5D)

2. 🐛 **GitHub Issues** → [Open a waitlist issue](https://github.com/ys666888-6688/deepseek-api/issues/new?template=waitlist.yml)

3. ⭐ **Star this repo** to get notified when we launch

---

## Architecture

```
You → api.deepseekapi.com/v1 (EU Frankfurt)
                    ↓
              License validation
                    ↓
         Intelligent model routing
                    ↓
              DeepSeek V4 Pro API
```

- **EU-hosted** for GDPR compliance and low latency
- **99%+ uptime** target with failover
- **Zero logging** of your prompts (privacy-first)

---

## FAQ

<details>
<summary><b>Is this official DeepSeek?</b></summary>
No — we're an independent API provider. We purchase DeepSeek API access and resell it to developers who can't access it directly. Think of it like buying AWS credits from a reseller.
</details>

<details>
<summary><b>What if DeepSeek goes down?</b></summary>
We monitor DeepSeek's API status and have fallback routing. Your API key works as long as our service is up.
</details>

<details>
<summary><b>Can I use this in production?</b></summary>
Absolutely. The Launch plan ($79/120M tokens) is designed for production workloads.
</details>

<details>
<summary><b>Refund policy?</b></summary>
14-day money-back guarantee. Unused tokens fully refunded, no questions asked.
</details>

<details>
<summary><b>What payment methods?</b></summary>
Card (Visa/Mastercard) and PayPal. Processed securely through Lemon Squeezy.
</details>

<details>
<summary><b>Can I use the OpenAI Python SDK?</b></summary>
Yes — just change `base_url` to our endpoint. Works with LangChain, LiteLLM, and any OpenAI-compatible library.
</details>

---

## Status

🟡 **Coming Soon** — [Join the waitlist](https://github.com/ys666888-6688/deepseek-api/issues/new?template=waitlist.yml) for early access.

---

*Made with ❤️ for the global dev community. DeepSeek is too good to be China-only.*
