# DeepSeek V4 Pro — API Access for International Developers

> **GPT-4o level AI at 1/5 the price. No Chinese phone number required.**

[![Model](https://img.shields.io/badge/Model-DeepSeek%20V4%20Pro-blue)](https://deepseek.com)
[![Status](https://img.shields.io/badge/Status-Coming%20Soon-orange)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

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
    base_url="https://api.deepseekapi.com/v1"  # our endpoint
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

**Same class. 1/17 the price.** Source: [Artificial Analysis](https://artificialanalysis.ai)

---

## 🚀 Join the Waitlist — Get Early Access

**We're launching in test mode now.** First 50 signups get **launch pricing locked in forever**.

### How to join:

⭐ **Star this repo** + 📧 **Drop your email in [Issues → Waitlist](https://github.com/deepseekapi/deepseek-api/issues/1)**

We'll email you a private checkout link as soon as we launch. No spam. One email.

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

**Q: Is this official DeepSeek?**
A: No — we're an independent API provider. We purchase DeepSeek API access and resell it to developers who can't access it directly. Like buying AWS credits from a reseller.

**Q: What if DeepSeek goes down?**
A: We monitor DeepSeek's API status and have fallback routing. Your API key works as long as our service is up.

**Q: Can I use this in production?**
A: Absolutely. The Launch plan is designed for production workloads.

**Q: Refund policy?**
A: 14-day money-back guarantee. Unused tokens fully refunded.

---

## Status

🟡 **Coming Soon** — Join the waitlist above for early access.

---

*Made with ❤️ for the global dev community. DeepSeek is too good to be China-only.*
