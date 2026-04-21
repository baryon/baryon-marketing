# Layer 1 · 抢入口（Entry Channels）

> 不是所有渠道都要做。挑 2-3 个匹配你 ACV + 产品形态 + ICP 的渠道，ALL IN；其他渠道全部忽略。
> "市场做减法"—— 单仁

## 核心判断：渠道不是并行的，是堆叠的

海外软件营销的渠道不是"多做几个提高曝光"的逻辑，而是**每个渠道都要打穿才有 ROI**。同时铺 10 个等于都没做。

默认分配原则：

- **1 个主渠道**（80% 时间精力）：最匹配你 ACV + ICP 的那个
- **1-2 个辅助渠道**（20% 时间精力）：和主渠道有复用性的（例如 SEO + GEO / X + newsletter）
- **其他全部砍掉**

## 渠道选择矩阵

按 **ACV（年单价）× 产品形态（self-serve vs sales-led）× 创始人英文写作意愿** 选：

| ACV | Self-serve | Sales-led | 创始人不写英文 |
|---|---|---|---|
| **<$500/yr** (consumer / indie) | PH + Reddit + SEO/GEO + Newsletter | N/A (ACV 不支撑 sales-led) | Programmatic SEO + Paid |
| **$500-5k/yr** (SMB self-serve) | SEO/GEO + Founder X/LinkedIn + Newsletter | 不推荐 | pSEO + Podcast sponsorship |
| **$5k-50k/yr** (mid-market) | Founder-led Content + G2/reviews + Podcast tour + Outbound | Case studies + LinkedIn + ABM | 外包 SDR + ABM |
| **>$50k/yr** (enterprise) | 罕见 | Events + PR + Analyst relations + ABM + ROI case studies | Sales team + events |

**Dev tool 特殊通道**：GitHub + HN + Dev.to + conference talks + MCP server registry，不管 ACV 如何都可以走。

**AI 产品特殊通道**：GEO（被 ChatGPT/Perplexity/Claude 引用）+ MCP server + OpenAI GPT Store + newsletter sponsorship + 创始人 X thread。

## 10 个核心渠道的 2026 打法

### 1. Product Hunt（PH）

**适合**：consumer / indie / prosumer / 小团队 SaaS。不适合 enterprise。

**2026 现状**：算法改版后更看重 **quality signals**（评论、maker reply、dwell time），不是 raw upvote。顶部 launch 一天能带 5k-50k 访问。转化基准：15-25% visitor→signup、35-45% signup→activated、5-10% activated→paid。

**Hunter vs maker-led**：hunter 已经被高估，2026 年 maker-led + 强 pre-launch email list 超过 hunter-led。LinkedIn DM 到你网络的转化率 ~60%。

**Pre-launch 准备（3-4 周前）**：
- [ ] Teaser page + 邮件收集
- [ ] Newsletter 预热（3 封）
- [ ] 5-10 张精修截图 + demo GIF（<10s 自动播放）
- [ ] Tagline A/B 测试
- [ ] Slack / Discord 盟友预约（提醒帮顶 + 评论）

**Launch day**（周二/周三/周四 12:01 AM PT）：
- [ ] Maker comment（把 pre-launch 邮件的精华放评论区）
- [ ] LinkedIn + X 公告，@ 目标社区的 ally
- [ ] 每 2 小时回评论一次，保持 velocity
- [ ] 避免刷票：velocity 超过 100/hr + 账号地理集中 → 被算法降权

**Post-launch**：
- [ ] "Featured on PH" badge 贴 landing
- [ ] 邮件给 upvoter
- [ ] "We made it" retro 发 X / LinkedIn
- [ ] 顺势上 BetaList / Uneed / MicroLaunch / FazierHQ / SaaSHub / Indie Hackers

**红灯**：
- 没有 email list 就 launch（核心 engine 缺失）
- 刷票 / 买 upvote（PH 2025 之后可以 detect，一禁永禁）
- 周一 launch（算法 reset 噪声）

### 2. Hacker News "Show HN"

**适合**：dev tool / 开源项目 / 技术向产品 / 有技术 depth 的 AI 产品。**不适合**：一般 consumer app。

**关键**：HN 用户 = 工程师 + 极度怀疑。语言**谦逊**。

**Title 模板**：`Show HN: [Product] – [one clause describing what it does]`
- ✅ `Show HN: DraftSmith – I turn founder interviews into investor updates`
- ❌ `Show HN: The FASTEST AI writing tool EVER!!!`

**Body 结构**（3-6 段短文）：
1. 问题 / 我遇到什么情况
2. 我的做法 / 怎么解决
3. 技术上有意思的点 / tradeoff
4. 现在的限制 / 不能做什么
5. 想要什么反馈

**Launch time**：周一/周二/周三 US Pacific 早上。

**评论处理**：
- **先承认批评里对的部分**（你说服不了批评者，但能说服所有读评论的人）
- 不要删评论、不要关 thread、不要和用户吵
- 有 GitHub repo 就放（"runnable" signal）

**ROI**：一次上首页 = 10k-50k 访问。转化 2-5%（工程师占多数，试用型多，但质量高，LTV 高）。配 nurture drip。

**红灯**：
- 营销腔 title / body
- 产品是个 waitlist 或 stealth landing，HN 打开即骂
- launch 后关评论 / 删差评

### 3. Reddit

**适合**：所有类型，只要找到对的 subreddit。**关键**：Reddit 反 self-promotion 最严。10 条 helpful 评论 : 1 条产品提及 的比例。

**起手**：先在目标 subreddit 建 karma，2-4 周后再发产品。

**Subreddit 地图**（按产品类型）：
- **Indie / maker**：r/SideProject（最友好）、r/indiehackers、r/SaaS、r/Entrepreneur、r/startups、r/EntrepreneurRideAlong
- **Dev tools**：r/webdev、r/programming、r/selfhosted、r/opensource、r/devops、r/reactjs、r/Python
- **AI products**：r/ChatGPT、r/LocalLLaMA、r/OpenAI、r/artificial、r/PromptEngineering
- **Vertical**（挑 2-3 个 fit 你 ICP 的）：r/marketing、r/smallbusiness、r/Notion、r/ProductManagement、r/Design

**有效 post 格式**：
- 诚实创业者故事（"2 months of failure" 这种 post 经常在 r/SaaS 登顶）
- "I built X, here's what I learned"
- **绝不要**销售文案

**AMA**：等你有真实收入/故事可讲才做。

**红灯**：
- 新账号 + 直接发产品 → 永 ban
- 同一个链接发多个 subreddit（自动 shadowban）
- 在评论里植入产品链接而不披露 → 永 ban

### 4. Indie Hackers

**适合**：所有 indie / bootstrap / solo founder。

**节奏**：每 2-4 周发一个**里程碑** post。"first $100 MRR"、"1,000 users"、"first paying enterprise"、"churn 教训"。

**"失败 post" 比 "成功 post" 互动高 ~2 倍**。

**ROI**：单条爆款 200-2k 直接流量；长期是"创始人可信度"的社交凭证，被其他 post / 媒体引用。

### 5. Twitter / X "Build in Public"

**2026 现状**：Grok 驱动的算法 + 非 Premium link suppression →
- 想分发 link 必须 Premium
- **回复权重比 likes 高 ~150x**（算法视 reply 为深度信号）
- 文字/图片比视频好 ~30%
- 小账号（<1k followers）自然流量暴跌

**小账号增长 = Reply Guy 策略**：
- 70% 战略回复（给 follower 比你多 2-10x 的账号，在他发推 15 分钟内回）
- 30% 原创
- 典型数据：每天 50 条战略回复 → 月涨 350-1000 followers

**Thread 解剖**：
1. Hook（一个反常识断言）
2. 5-9 条短推，每条包含 specific number / fact
3. CTA（follow / reply / DM me）

**"Build in public" 原则**：
- 具体（$12,453 MRR，不是 "growing fast"）
- 诚实（挣扎 > 打磨过的成功）
- 创始人面孔（不是公司账号）

**权威模板**：Pieter Levels（ACP funnel: Audience → Community → Product）、Marc Lou（transparent revenue）、Tony Dinh（dev tool shipping cadence）、Arvid Kahl（bootstrap SaaS）。

### 6. LinkedIn

**2026 现状**：organic reach 同比 -50%，**每条 post 互动 +12%** → 算法奖励 substance。**3-5 条高质量 > 每日低质量**。

**为什么是 B2B SaaS 的主战场**：
- 员工 / 创始人 post 互动 **8x** company page
- 79% B2B 决策者忽视 cold DM → founder thought leadership 是 pipeline 来源
- 短视频（<90s）+ 前 3 秒 pattern-interrupt 是最高性能格式
- LinkedIn leads 报告比 FB 高 **277%**（for B2B）

**结构**：
- Hook（首行，手机端只显示 2 行）
- 具体故事 / 数字
- 教训 / 观点
- 1 个问题结尾引发评论

**红灯**：
- 公司账号占主导（而不是创始人账号）
- 转发别人的内容（LinkedIn 算法不喜欢 share）
- corporate speak（"leveraging synergies to drive outcomes"）

### 7. SEO for SaaS

**2026 还是 compounding 引擎**，但方式变了：AI Overview 吃掉 top-of-funnel，但 **alternatives / vs / comparison 页 + 程序化 SEO 反而更值钱**。

**5 个最高 ROI 的关键词 archetype**：
1. **JTBD**："how to [job]"
2. **Comparison**："[competitor] vs [us]"、"best [category] tools"
3. **Alternative**："[competitor] alternative" —— **单类最高 intent**
4. **Integration**："[X] + [Y]"（Zapier 25k+ 页就这么来的）
5. **Free tool SEO**：calculator / analyzer / generator 页（HubSpot / Clearbit / Ahrefs 标准打法）

**程序化 SEO（pSEO）2026**：
- Zapier、UserPilot、Monday.com 都靠 pSEO 做到 100w+ 月访问
- 标准 stack：data source (Clay / scraper / internal DB) → Airtable → Zapier → Webflow / Framer CMS
- **2024 Google "scaled content abuse" 更新**：每页必须有 unique value（data / UGC / comparison logic），纯模板填充被惩罚

**反面**：thin listicle、"ultimate guide" 无原创数据、pure keyword targeting —— 2026 在死。

### 8. GEO（Generative Engine Optimization）

**见 `06-ai-era-geo.md` 专篇**。要点：

- ChatGPT 重 Wikipedia + 结构化内容
- Perplexity 总带引用，重 Reddit + LinkedIn + G2
- **在关键页顶部放一段 50-80 字"直接可抄的答案"**
- JSON-LD schema：Organization + FAQPage + Article + Product + SoftwareApplication
- **原创数据 = 最高价值引用源**
- 工具：Profound ($99+/mo)、Otterly ($29+/mo)、AthenaHQ ($295+/mo)

### 9. GitHub（开源 / dev tool）

**Core play**：README = landing page。

- Hero GIF（<10s）
- 一句话 value prop
- 3 行 install
- 截图
- Star history chart（底部）
- 清晰的 contribution guide

**Star velocity playbook**：
- 先从个人网络拿 100-200 star
- 然后公开 promotion 的 48 小时内点燃 PH + HN + Reddit + X → 触发 GitHub Trending
- "1000 stars in 1-3 months" 对有用工具是现实（AFFiNE 第一个月破 1000，Usertour 3 个月 1200）

**红灯**：star-farming（买 star、互推 star） → 被 GitHub / 社区识破代价极高。

### 10. Newsletter + Podcast

**Newsletter 是 2026 年 owned-audience 护城河**：

- 主流平台：**Beehiiv**（indie 默认，内置 ad marketplace + Boosts cross-promo）、Substack（写作者 brand 溢价）、ConvertKit/Kit（课程作者）
- Lead magnet：模板、cheat sheet、原创数据报告、"competitor teardown" 邮件
- Cross-promo CAC：**$1.50-3/subscriber**（Beehiiv Boosts / SparkLoop），是最便宜的付费获客

**Podcast 2026**：
- 上**别人的 podcast** 比做自己的 podcast 更值（12-24 个月都是 upside）
- 长对话 = 信任转化 + transcript 被 LLM 引用
- 对 ACV $5k+ 产品 ROI 最高
- 典型 tour：Lenny's Podcast、Indie Hackers、My First Million、The SaaS Podcast、Founders podcast

**Newsletter sponsorship**（最 undervalued 付费渠道）：
- TLDR newsletter ~$15k primary
- Morning Brew $50k+
- Vertical newsletters $500-5k
- 比 Google / Meta ads CAC 低很多，targeting 精准

## 渠道组合 4 套默认模板

基于你填的 ACV + 产品形态 + ICP，从这里抄：

### A. Dev tool / 开源（any ACV）
- **主**：GitHub + HN + 创始人 X（bd in public）
- **辅**：Dev.to / Hashnode + MCP server registry + conference talks

### B. B2B SaaS（ACV $500-5k, self-serve）
- **主**：SEO + GEO（含 alternatives/vs 页）+ 创始人 LinkedIn
- **辅**：G2 reviews + 1-2 个 podcast tour + newsletter

### C. Indie / Consumer AI（ACV <$500, self-serve）
- **主**：Product Hunt + X build-in-public
- **辅**：TikTok / YouTube demo + newsletter + MCP/GPT Store

### D. Mid-market SaaS（ACV $5k-50k）
- **主**：创始人 LinkedIn + G2 + 定向 podcast tour
- **辅**：programmatic alternatives 页 + case study + newsletter sponsorship

## 渠道决策 7 问（Channel-Fit Questions）

诊断当前渠道是否对位：

1. 你 ICP 现在**已经在哪里花时间**？说出 3 个具体地方（subreddit / Discord / newsletter / LinkedIn 圈子 / podcast）。说不出 → 你不懂 ICP。
2. 你 ACV 是什么？（<$500 / $500-5k / $5k-50k / >$50k）—— 对应渠道优先级见上面矩阵
3. **创始人愿意做公开面孔吗**？愿意 → newsletter / podcast / LinkedIn / X / speaking；不愿意 → programmatic SEO / paid / 社区种子
4. 产品**天然可视 / 可 demo 吗**？可以 → TikTok / YouTube / X 短视频 demo / PH；不可以 → 长文 / SEO / G2 / 可信源 PR
5. 你的品类**已有高 intent 搜索量吗**？有 → SEO + GEO + alternatives/vs 页；没有 → category creation + founder thought leadership + 社区
6. 创始人**英文写作产能**？高 → founder-led newsletter flywheel；低 → 视觉内容 + paid + ghostwriting 合作
7. 你 ICP **找推荐时会问 AI 吗**？（dev / marketing / productivity tool → 是；受监管 enterprise → 弱）是 → GEO 最高优先级；否 → 传统 SEO + direct sales

## 红线总结

🔴 **永远不要**：
- 同时铺 >3 个渠道
- 跳过 "ICP 在哪" 直接挑渠道
- 给 self-serve $29 产品做 sales-led outbound
- 给 enterprise $50k+ 产品依赖 Product Hunt
- 买 upvote / 买 GitHub star / 刷 LinkedIn 互动
- 从 Reddit 发完立刻 self-promotion
- 用新账号发产品（karma 必须先累积）

## 引用

- Demand Curve PH Playbook、Mkt1 Dev Tool Launch Guide、Flo Merian
- HN Show HN Guidelines、Lenny's Newsletter
- Pieter Levels、Marc Lou、Tony Dinh、Arvid Kahl
- Ahrefs、Reforge（Corey Haines / SwipeWell）、Zapier pSEO case study
