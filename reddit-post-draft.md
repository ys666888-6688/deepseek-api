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

- ✅ Pay with any card or PayPal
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

**Looking for 10 beta testers** — full refund after testing in exchange for honest feedback. If you're interested, comment below or DM me.

*GitHub: [github.com/deepseekapi/deepseek-api](https://github.com/deepseekapi/deepseek-api)*

---

## 备选标题（轮换测试）

1. "PSA: DeepSeek V4 Pro (GPT-4o level) is now accessible without a Chinese phone number"
2. "I got tired of waiting for DeepSeek to accept international users, so I built a gateway"
3. "DeepSeek V4 Pro API — $9 for 10M tokens, OpenAI-compatible, no phone verification"

---

## 评论区回复模板

### Q: "This is just a reseller, why should I trust you?"

A: Fair question. You're right — we're a reseller, not DeepSeek themselves. Here's why it works:
- You get exactly the same model (DeepSeek V4 Pro) through an OpenAI-compatible endpoint
- We handle the Chinese registration, payment, and infrastructure headaches
- Your prompts are never logged — privacy-first
- EU-hosted, GDPR-compliant
- 14-day refund policy, no questions asked

Think of it like buying AWS credits from a reseller. Same service, easier access.

### Q: "What's your price per million tokens vs OpenRouter?"

A: OpenRouter lists DeepSeek V4 Pro at $0.43/$0.87 per M tokens input/output (they price at cost). Our Starter plan works out to $0.90/M tokens on average.

**We're not competing on price-per-token.** We're competing on:
- No subscription — one-time purchase
- Instant access (OpenRouter sometimes has availability issues with V4 Pro)
- English support and docs
- Simpler pricing (no confusing token math)

If you're optimizing for raw token cost, OpenRouter is great. If you want the simplest way to try DeepSeek V4 Pro with an actual working API and English docs, that's us.

### Q: "What happens when DeepSeek changes their API terms?"

A: We monitor DeepSeek's terms and API changes closely. Our business is designed around a margin that can absorb reasonable price changes. In the unlikely event that DeepSeek blocks reseller access entirely, we'll refund all unused credits.

### Q: "Can I use the official OpenAI Python SDK?"

A: Yes — just change `base_url` to our endpoint:

```python
from openai import OpenAI
client = OpenAI(
    api_key="your-key",
    base_url="https://api.deepseekapi.com/v1"
)
```

Everything else stays the same. Works with LangChain, LiteLLM, etc.

### Q: "Is V3 available too? R1?"

A: Starting with V4 Pro as our core product. V3 and R1 coming as add-ons if there's demand.

---

## 发布时间建议

- **最佳窗口**: 周二到周四，美东时间 9-11 AM（北京时间 9-11 PM）
- **避免**: 周五晚、周末（流量低）
- **首次测试**: 今晚 10 PM（北京时间）= 美东 10 AM

## 发布前 Checklist

- [x] README 写好
- [ ] GitHub 仓库创建 + push
- [ ] 加入 waitlist Issue
- [ ] 准备 3 条不同风格的评论（测试哪条效果好）
- [ ] 确认今天可以发

---

## 风险控制

- **不要提"官方合作"** — 明确说是 reseller
- **不要攻击 DeepSeek** — 说"他们专注中国市场，我们服务国际用户"
- **回复语气** — helpful, transparent, not defensive
- **如果帖子被删** — 换标题重新发，r/LocalLLaMA 对 indie 项目宽容度较高
