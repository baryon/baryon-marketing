# AI 时代营销：GEO + Agent 分发 + 中国 founder 出海坑

> 单仁：AI 时代的新红利是"入口再聚合"；AI 放大效率，但信任仍是成交的最后门槛；**可以短暂骗到算法，骗不过真实买家。**
>
> 本篇所有数据为 2026 年状态，建议每 6 个月复审。

## 一、GEO（Generative Engine Optimization）

### 定义

GEO = 让你的产品在 **ChatGPT / Perplexity / Claude / Gemini / Bing Copilot** 的回答里被引用、被推荐、被描述。

**GEO ≠ SEO**：
- SEO 是 deterministic 排名（同一 query 相同结果）
- GEO 是 **probabilistic citation**（同一 query 每次答案不同，月度源漂移 40-60%）
- SEO 看 click，GEO 看 **brand mention**（AI 答案常常描述但不 link）

### 为什么 GEO 2026 年必做

- AI-referred 会话 2025 上半年 YoY +527%
- Gartner 预测 2026 年 organic search traffic 下降 ~25%
- 有完整 schema markup 的网站 AI citation 率高 ~44%
- Top Google link 和 top AI-cited source 的重叠从 70% 跌到 <20% —— **是完全独立的战场**

### 每个主要 LLM 怎么挑引用（2026 年数据）

| LLM | 主要引用源偏好 |
|---|---|
| **ChatGPT**（~70% AI-search traffic） | Wikipedia ~48%、结构化内容（bullet、FAQ）、Reddit（Sept 2025 下调到 ~10%） |
| **Perplexity** | 总带引用、偏 Reddit、LinkedIn、G2（2025/10 Reddit 诉讼后 Reddit 份额降，YouTube 上升） |
| **Google AI Overviews / Gemini** | FAQPage + HowTo schema、短定义、trusted domains、YouTube |
| **Claude** | Authoritative + recent sources、citation-dense、industry reports、结构化 expository prose |
| **Bing Copilot** | 类似 ChatGPT 但偏 Microsoft 生态 + LinkedIn |

### llms.txt 2026 年状态

- 无主流 AI 平台正式承诺将其作为 first-class input
- ~0.1% AI crawler 请求触达 /llms.txt
- **开发者工具**（Cursor / Aider / Continue / RAG frameworks）确实读
- 建议：发（成本低、upside 不确定），但不要作为核心 lever

### 有效 GEO 战术（按 ROI 排）

1. **"Directly answerable" 50-80 字段**：每个关键页顶部放一段 LLM 可直接 lift 的答案。例：
   > "DraftSmith is an AI research assistant that turns founder interviews into structured investor updates. It's built for Series A/B SaaS founders who write monthly board reports. Unlike ChatGPT + Notion workflows, DraftSmith preserves interview context, generates board-ready formatting, and exports to Stripe/Notion with one click."

2. **JSON-LD schema 全家桶**：
   - Organization（公司实体）
   - FAQPage（Q&A，极高 LLM citation 率）
   - Article（每篇博客）
   - Product 或 SoftwareApplication（产品本身）
   - HowTo（教程）
   - BreadcrumbList（导航）

3. **原创数据 = 最高价值引用源**
   - State of X 年度调研
   - 公开 benchmark
   - 从产品内部挖出可公开的 usage data
   - 自己做的 competitive analysis 数据表

4. **实体一致性**（Entity Consistency）：
   - 官网 + Wikipedia（合格就写，高价值）+ Crunchbase + G2 + LinkedIn + GitHub Org 都用**统一**品牌描述 + 品类关键词
   - AI 检索靠的是实体图谱，不是 keyword match

5. **Reddit / HN / 行业论坛的真实讨论**：
   - 以创始人 / 专家身份参与，**不 astroturfing**
   - 2025 OpenAI 降低 Reddit 引用权重后仍然重要（仅是 ChatGPT 降，其他 LLM 仍高）

6. **Authoritative reference > Volume**：
   - 一次 Gartner / TechCrunch / The Verge 深度报道 >> 50 篇 SEO 博客
   - 一次 Lenny's Podcast 访谈 >> 100 条 X 推文

7. **Alternatives / vs 页**：
   - "Alternatives to X"、"X vs Y" 是 Perplexity + ChatGPT 最常引用的页型
   - 诚实对比（不要全推自己），反而建信任 + 被引用

8. **Podcast 访谈 + transcript**：
   - 长对话 → transcript 被 LLM 吸收
   - 对 ACV $5k+ 产品 ROI 尤其高

### 会被惩罚的黑帽（绝对不做）

- **Prompt injection**（2025 年起几乎全被 AI 免疫）
- **Cloaking**（给 AI crawler 看一版，真人看另一版）
- **AI-generated PBN**（AI 大量生成外链网站）
- **假作者 / 假评论**（AI 检测越来越狠）
- **刷 G2 / TrustPilot review**（平台已上 AI 检测）

### 测量工具（2026 年定价）

| 工具 | 起价 | 适合 |
|---|---|---|
| **Profound** | $99/mo 起（standard $499） | 企业级、跨平台监测 |
| **AthenaHQ** | ~$295/mo | 有 GA4 + Shopify 收入归因 |
| **Otterly.AI** | Lite $29/mo（10 prompts） | 最便宜、solo / indie |
| **Scrunch AI** | $250/mo（年付） | 反向做"AI 友好版"站点 |
| **HubSpot AEO** | 免费（HubSpot 订阅内） | 已用 HubSpot 的团队 |

### GEO 的 "brand mention" 时代

AI 常常描述产品**不带 link**："Tools like Linear, Height, and Shortcut..."

指标从 CTR 变成 **share of voice in LLM answers**。你监测的不是"我有多少点击"，是"给定 N 个 prompt，我的品牌被提及几次、怎么描述的"。

## 二、Agent Marketing（AI Agent 分发，2026-2027 早期信号）

### 快速现状

- **Google Universal Commerce Protocol（UCP）** 2026 年 1 月发布，Shopify / Etsy / Wayfair / Target / Walmart 首批 → 第一个生产级 agent-to-merchant 协议
- eMarketer 预测 2026 年 AI 平台驱动 **$20.9B 零售**（~4x 2025）
- **MCP（Model Context Protocol）** 2026 Q1 已破 10,000+ public server + 97M 月 SDK download
- Three dominant MCP hubs: **mcp.so、Smithery、PulseMCP**

### 怎么开始为 agent 做营销

即使 2026 年 humans 还是 primary buyer，以下几件事成本低、upside 大：

1. **ship MCP server**（dev tool / workflow 产品）→ 接入 Claude Code / Cursor / Continue / Replit Agent
2. **SoftwareApplication JSON-LD schema** 上齐 → agent 读机器可读产品信息
3. **透明 pricing 暴露**（JSON endpoint `/pricing.json` 或 API）
4. **Marketplace 上架**：
   - OpenAI GPT Store
   - Anthropic Projects
   - Poe bots
   - Vercel Agent Gallery
   - Hugging Face Spaces
   - n8n / Zapier / Make
5. **Machine-readable documentation**：产品 docs 结构化（clear endpoint、params、examples）

### 对 AI 产品的特殊意义

AI 产品 2026 年赢家的 pattern：
- **wedge 到一个具体 workflow**，不是 "AI for everything"
- 通过**集成**分发（ship 为 MCP server + GPT + Cursor extension + Raycast extension）
- 多渠道同时 list，作为 agent-discovery surface

## 三、Chinese Founder 做海外软件的 10 个常见坑

### 1. 直译美国竞品文案
机器翻译 + 中式英语 = uncanny valley。美国买家 3 秒识别。解决：雇 US-native ghostwriter / editor，月预算 $2-5k 值得。

### 2. 不做 GDPR / CCPA / DPA
Lands 跑被用户投诉 → 被 Stripe 冻结 → 被下架。至少做：
- Privacy policy + Terms（Termly / Iubenda 生成器 $10/mo）
- Cookie banner（Cookiebot / Cookie Script）
- GDPR 同意
- DPA on request（至少有个模板）
- SOC 2 准备（enterprise 客户会问）

### 3. 渠道照搬国内打法
私域、KOL 种草、直播带货、公众号 → 海外都不适用。对应映射：
- 私域 ≈ Discord / Slack + newsletter
- KOL ≈ 相关 newsletter sponsor + podcast tour
- 直播 ≈ 无直接对应（Twitch / YouTube live 形态不同）
- 公众号 ≈ Substack / Beehiiv newsletter + LinkedIn

### 4. 定价锚太低
$5 / $15 / $49 = "cheap / offshore" signal（尤其 B2B）。默认 $29 / $79 / $199+，翻倍测试看数据。

### 5. 无 Founder Face
"We are a company founded in 2020" = ❌。"Hi, I'm [Name], I built this because ..." + 真人照片 + LinkedIn 链接 = ✅。

### 6. 支付摩擦
**Stripe** 是标准（+ Stripe Atlas 做海外注册）。**LemonSqueezy / Paddle** 作为 Merchant of Record 替代 → handle 全球 VAT/税 → 对 solo founder 巨大胜利。

### 7. Domain / Hosting 选错
- 用 .com（不要 .cn 或 .io + 中国 DNS）
- Vercel / Cloudflare / AWS host（不要中国境内节点 → latency + trust 问题）
- 不要用 `.cn` 邮箱做商业联系

### 8. Time Zone / Support 不对位
美国 B2B 默认期待：
- 工作日 US business hours 内有 reply（至少 async）
- Intercom / Crisp 7×24 bot 接第一道
- 创始人个人 email 可达
- Discord/Slack public channel 社区互助

### 9. 语言 voice 不统一
同一产品 landing / docs / blog 是三种人写的三种语气 → 品牌混乱。投资一个 US-native editor 做一致性 pass。

### 10. 抄 Y Combinator 语气
"We're building X. We're looking for Y. We're excited to Z." —— 美国年轻创业者用，但对 B2B 买家没太大信任加成。真诚的 founder 故事 + 具体案例 + 数据 > YC clone 语气。

## 四、GEO / AI 分发的完工标准

- [ ] 关键页顶部都有 50-80 字 "directly answerable" 段落
- [ ] JSON-LD schema 全家桶 on
- [ ] 至少 1 份原创数据 / benchmark 发布（即使小样本）
- [ ] 实体一致性：官网 + G2 + LinkedIn + Crunchbase 用统一品牌描述
- [ ] 如果是 dev tool / AI 产品：至少 1 个 marketplace listing（MCP server / GPT / Cursor extension）

## 一句话总结

**2026 年海外软件营销赢家 = 定位钉死 + 2-3 个匹配渠道 + 1-2 个 hero asset + 反 AI 的信任资产 + 透明 pricing。**

短期可以骗算法，长期只有信任成交。

## 引用

- Frase / LLMrefs / Enrich Labs — GEO 2026 state
- eMarketer — FAQ on GEO/AEO 2026
- Search Engine Land — llms.txt 提案状态
- Stackmatix / Rankeo — Structured Data for AI Search
- Profound / Otterly.AI / AthenaHQ — GEO 工具对比
- TechCrunch — Google UCP 协议公告
- Anthropic — MCP 生态数据
