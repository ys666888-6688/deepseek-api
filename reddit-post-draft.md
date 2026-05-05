# Reddit 发帖草稿 — r/LocalLLaMA

## 主帖

**Title:** DeepSeek V4 Pro API access WITHOUT a Chinese phone number — launching soon, looking for beta testers

**Body:**

Hey r/LocalLLaMA,

Like many of you, I've been frustrated watching DeepSeek V4 Pro benchmarks — it matches GPT-4o at 1/17 the price — but being completely locked out because:

- Requires a Chinese phone number to register
- Alipay/WeChat Pay only
- API docs are Chinese-only

So I built a solution: **deepseekapi.com** — a straightforward API gateway that gives you DeepSeek V4 Pro access with:

- ✅ Pay with any card or PayPal (via Lemon Squeezy)
- ✅ OpenAI-compatible API (drop-in replacement)
- ✅ English docs and support
- ✅ EU servers for low latency
- ✅ License keys auto-delivered on purchase

**Plans (one-time purchase, not subscription):**

| Plan | Price | Tokens |
|------|-------|--------|
| Starter | $9 | 10M |
| Builder | $29 | 40M |  
| Launch | $79 | 120M |

**Launching in test mode — looking for 10 beta testers** who'll get full refund + lifetime launch pricing in exchange for honest feedback. 

📧 Drop me an email if interested: deepseekapi@proton.me

Or ⭐ the GitHub repo (coming online soon): github.com/ys666888-6688/deepseek-api

---

## 备用标题（轮换测试）

1. "PSA: DeepSeek V4 Pro (GPT-4o level) is now accessible without a Chinese phone number"
2. "I got tired of waiting for DeepSeek to accept international users, so I built a gateway"
3. "DeepSeek V4 Pro API — $9 for 10M tokens, OpenAI-compatible, no phone verification"

---

## 评论区回复模板

### Q: "This is just a reseller, why should I trust you?"

Fair question. We're a reseller, not DeepSeek themselves. We handle the Chinese registration, payment, and infrastructure so you don't have to. Your prompts are never logged (privacy-first), EU-hosted, GDPR-compliant. 14-day refund policy, no questions asked.

### Q: "What's your price vs OpenRouter?"

OpenRouter: $0.43/$0.87 per M tokens (at cost). Our Starter: $0.90/M. **We're not competing on per-token price.** We're competing on one-time purchase (no subscription), guaranteed availability, and English support. If you want the absolute lowest per-token cost, OpenRouter is great. If you want the simplest way to try DeepSeek V4 Pro with a working API and docs, that's us.

### Q: "What happens when DeepSeek changes their API terms?"

We monitor DeepSeek's terms closely. Our margin can absorb reasonable price changes. In the unlikely event of blocked access, we refund all unused credits.

### Q: "Can I use the official OpenAI Python SDK?"

Yes — just change `base_url`:

```python
from openai import OpenAI
client = OpenAI(
    api_key="your-key",
    base_url="https://api.deepseekapi.com/v1"
)
```

Works with LangChain, LiteLLM, etc.

---

## 发布时间

- **最佳**: 周二到周四，美东 9-11 AM = 北京时间 9-11 PM
- **今晚** 10 PM 北京时间 = 美东 10 AM ✅

## 发布前 Checklist

- [x] README 定稿
- [x] 定价确定 ($9/$29/$79)
- [x] Reddit 草稿完成
- [ ] GitHub 仓库上线
- [ ] 发帖

## 风险控制

- ❌ 不说是"官方合作" → 明确说 reseller
- ❌ 不攻击 DeepSeek → "他们专注中国市场"
- ✅ 语气: helpful, transparent
- ✅ 如果帖被删 → 换标题重发
