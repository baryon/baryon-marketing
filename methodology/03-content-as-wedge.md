# Layer 2 · 做传播（Content as Wedge）

> 不是日更，是**一两个 hero content asset 撬动一年分发**。
> 在 AI 泛滥的时代，thin content 价值趋近于零；original + opinionated 的内容反而更值钱。

## 核心命题：从"日更"到"英雄资产"

2020 年的内容营销：每周 3 篇博客 + SEO → 排名 → 获客。

2026 年的内容营销：AI Overview 吃掉大部分 top-of-funnel 流量，AI 内容农场崩塌（消费者对 AI 内容偏好从 2023 年 60% 降到 2026 年 26%）。thin content 不再 compound。

取而代之的是：

- **Hero asset**：1-2 个值得被 AI 引用、被人分享、被业界引用的旗舰内容
- **Distribution before creation**：先有 audience 再写内容，不是"写完了希望 SEO 排上来"
- **Founder POV**：带立场、带经验、能吵起来的内容

## 一、Hero Content Asset 的 4 种类型

### 类型 1 · 原创数据 / Benchmark 报告

**最高杠杆的一种**。数据是 AI 时代的最强引用源（AI 模型 prefer primary sources over secondary summaries）。

典型例子：
- **State of AI Engineering**（Swyx）— 每年对 AI engineer 做调研
- **SaaS Pricing Benchmark**（OpenView / Kyle Poyar）
- **DevTools Market Map**（多家 VC 做）
- **A product's own usage data**（如 Linear 公开过自己的 issue cycle time）

怎么做：
- 拿自己产品的 usage data（有的话）
- 做一次 500+ 人的调研（不用太多，500 够引用）
- 对比 2-3 个公开数据源做 meta-analysis

**Chinese founder 起手推荐**：做**你产品 niche 里第一个**原创 benchmark（"State of X in 2026"），因为往往没有人做过这个 niche。

### 类型 2 · Definitive How-To 指南

在**某个具体任务**上做最全、最深、最对的教程。

特征：
- Long-form（5000+ 字）
- 带真实截图、代码、具体数字
- 带 FAQ
- 更新日期明显

典型例子：
- **"How to launch on Product Hunt"**（多个 SaaS founder 版本）
- **"The Complete Guide to Growth Loops"**（Reforge）
- **Stripe's integration tutorials**

好处：
- SEO compound 慢但持久
- 被 AI 作为 "HowTo" schema 抓取概率高
- 分享 / 引用价值高

### 类型 3 · Comparison / Alternative Hub

"X vs Y"、"Alternatives to Z"、"Best tools for [ICP]"。

**intent 最高的关键词 archetype**。搜"Notion alternatives"的用户，不是想了解 Notion，是想换。

结构：
- 对比表（功能 + 价格 + 适合人群）
- 每个备选 200-400 字独立 section
- "为什么我们推荐 X for Y use case"（诚实，不要只推自己）
- Pros / Cons 并列

**Chinese founder 做这个要诚实**：推 competitor 在某些场景赢的地方，反而建立信任。假装自己什么都强 → AI 和真买家都能看穿。

### 类型 4 · 创始人 POV 长文

带立场、有经验、可引用、能吵起来的观点文。

典型例子：
- **Pieter Levels** — "Why I open source my revenue"
- **Marc Lou** — "ShipFast was my 20th project"
- **Lenny Rachitsky** — "The product-market fit engagement threshold"
- **Julian Shapiro** — growth 长文
- **Packy McCormick** — industry essay

怎么写：
- **Take a stance**（"Most startups obsess about the wrong metric"）
- 用**具体的经历/数据**支撑（"I built 12 projects, here's what failed"）
- 必须**cite 得了**（别人引用你时能有 1 句可摘的 takeaway）
- 长（2000+ 字）
- 有 **distinctive voice**（AI 写不出你的语气）

## 二、内容选 1，不是选 4

**你只需要 1-2 个 hero asset**。然后：

- **发布**：blog + LinkedIn + X thread + newsletter + HN（如适合）+ Reddit（如适合）
- **改编**：长文 → 5-7 条 thread → 3 条 LinkedIn → 1 条 TikTok → 1 个 podcast talk
- **反复引用**：未来 12 个月所有分发都引用回这篇

**红灯**：不要每月都做一个新 hero asset。hero 的价值在于**反复撬动**。

## 三、Programmatic SEO（pSEO）

如果你愿意做工程化，pSEO 是 2026 年 B2B SaaS 最大的 organic lever。

### 案例参照

- **Zapier**：25,000+ integration page、"How to [X] with [Y]" 页、自动化 workflow 模板 → 300%+ traffic 增长
- **UserPilot**：10 个月 25k → 100k 月访问
- **Monday.com**：100k → 1.2M 月 organic 访问
- **Webflow**：模板页、博客、对比页全 programmatic

### Stack

- **Data source**：内部 DB / Clay / 爬虫 / 公开数据集
- **Data warehouse**：Airtable / Notion DB
- **CMS**：Webflow / Framer（Framer 在 indie 圈崛起）
- **Glue**：Zapier / Make / n8n

### 2026 红线

Google 2024 的 "scaled content abuse" 更新明确惩罚 thin pSEO。每页必须有 **unique value**：
- 原创 data
- UGC（用户评论 / 评分）
- 独特的 comparison logic
- 不同的 media（截图 / 视频）

**不是**填个模板 → 数据库套进去 → 10000 页。那种会被降权。

## 四、"Teach-first" 内容的原理

**Ahrefs / Moz / ConvertKit / HubSpot / Stripe** 都靠 "give away the playbook" 建了几十万订阅。

为什么 2026 年 teach-first 仍然有效（甚至更有效）：

- AI 能**summarize** 任何内容，但 AI **summarize 不了**独特经验 / POV / 声音
- Founder IP（founder 个人品牌）越来越难被 commoditize
- "Useful + opinionated" > "Comprehensive + neutral"

**谁做得好（2026）**：
- **Lenny Rachitsky**（weekly cadence + paid newsletter + podcast + 工作板 flywheel）
- **Tiago Forte**（productized methodology）
- **Packy McCormick**（distinctive voice、industry essays）
- **Julian Shapiro**（opinionated growth 长文）
- **Elena Verna / Kyle Poyar / Corey Haines**（PLG / growth 老手）
- **Wes Kao**（ops / career / writing）

**Chinese founder 可借鉴的路径**：

- 选 **1 个创始人** 做公开面孔（通常是 CEO / 技术 founder）
- 投资 **ghostwriter** 或 US-native editor（英文写作是绝对短板 → ROI 最高的外包）
- **建议每周 1 条 long-form + 3-5 条短内容（thread / LinkedIn post）**
- Compound 周期：6-12 个月才显效，别 3 个月就放弃

## 五、"Search with Attitude"（带观点的查询）

2026 年用户越来越多用 LLM 问**意见型**问题：

- "best X for Y?"
- "is X worth it?"
- "should I use X or Y?"
- "what's wrong with X?"

这些查询奖励**有立场**的内容。中立的 "ultimate guide" 输给有 POV 的 "Why I think X beats Y"。

Claude、Perplexity、ChatGPT 都更倾向引用**stance-bearing** 内容——因为中立内容它自己就能合成。

**对你的意思**：
- 敢 take position
- 敢说 tradeoff
- 敢指名批评（but 理性）
- 敢预测未来

## 六、英文写作质量门槛

**重要前提**：海外软件营销的英文写作质量门槛 2026 年被 AI 抬到极高。

### 红灯 headline（你的 landing 不能这样）

- "The AI-powered X platform"（什么 X、什么 platform、对谁？）
- "Fast, simple, secure"（adjective soup）
- "Transform your workflow with AI"（空话）
- "Experience the future of X"（烂俗）
- "All-in-one Y"（没选过边）

### 好 headline 结构（抄这个）

`[action verb] [specific outcome] in [specific scenario], without [specific failure mode]`

- **Linear**: "The issue tracking tool you'll enjoy using"
- **Superhuman**: "The fastest email experience ever made"
- **Loom**: "One video is worth a thousand words"
- **Notion**: "Write. Plan. Share. With AI at your side."
- **Vercel**: "Develop. Preview. Ship."

每个都**动词**打头 / **具体**、**反 adjective soup**。

### 文案外包的 3 档选择

- **ghostwriter**（$2-5k/month）：最高 ROI，每周 1 篇 long-form + 3-5 篇短内容
- **native editor**（$200-500/文章）：你写初稿，他们润色 + 改 voice
- **Fiverr 翻译**（$50-100/文章）：⚠️ 一般不推荐，机器翻译感重

## 七、"Distribution Before Creation" 原则

**错误顺序**：写 50 篇博客 → 希望 SEO 排上 → 希望有人看。

**正确顺序**：
1. 建 audience（newsletter / X / LinkedIn）
2. 写内容时，day 1 就有 N 个订阅者看
3. SEO 是副产品

在 2026 年 AI 吃内容的时代，**owned audience 是唯一真正属于你的分发**。算法可以明天把你 de-rank，AI 可以明天不引用你，但 newsletter 和 Discord 不会。

**起点**：上线 newsletter（Beehiiv / Kit / ConvertKit），哪怕只有 10 个订阅者，每周都发一次。

## 八、Hero Asset 的 12 周节奏

一个典型的 hero asset 从 idea 到 compounding 的 12 周：

- Week 1-2：idea + outline + 数据收集
- Week 3-6：first draft
- Week 7-8：US-native editor 润色 + 视觉
- Week 9：预热（在 X / LinkedIn 发 teaser）
- Week 10：正式发布（blog + newsletter + LinkedIn + X thread + HN / Reddit 如适合）
- Week 11：改编成 5 条 thread / 3 条 LinkedIn / 1 条 podcast
- Week 12+：反复引用，future 所有分发都回链这篇

## 完工标准

你完成 Layer 2 的 3 个硬指标：

- [ ] 至少 1 个 published hero asset（数据 / 长文 / 对比 hub / POV）
- [ ] Hero asset 有 ≥3 种分发形式（blog + thread + newsletter）
- [ ] 有 newsletter 订阅表单且至少每 2 周发一次

## 引用

- Ahrefs / Moz / ConvertKit / HubSpot — teach-first 内容派
- Lenny Rachitsky、Julian Shapiro、Packy McCormick — distinct POV 长文
- Zapier / UserPilot / Monday.com pSEO case studies
- Google 2024 "scaled content abuse" 更新说明
- Beehiiv / Kit / ConvertKit 对比
