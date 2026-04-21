# Layer 4 · 促成交（PLG / Pricing / Conversion）

> 流量来了 ≠ 成交。**漏斗底部 3 件事**决定你的 LTV：定价包装、激活设计、留存/扩张。

## 核心命题：加流量 ≠ 加收入

"我的流量上不来"往往是假命题。更常见的真相：
- 首周激活率 <40% → 问题在 onboarding 或 value prop，加流量只会增成本
- 定价锚太低（$9/$19）打美国 B2B → LTV 天花板锁死，不是流量问题
- 没有 expansion mechanic（seat / usage / feature gate）→ NDR <100%，天生亏损

Layer 4 的三件事按优先级：**定价 > 激活 > 留存/扩张**。

## 一、定价（Pricing & Packaging）

### 3-tier 默认结构

86% 的 >$100M SaaS 用 3-tier。不要 4-5 tier（indie 产品决策瘫痪）。

标准结构：

| Tier | 名字 | 定位 | 目标人群 |
|---|---|---|---|
| Tier 1 | Free / Starter | 钩子 + activation | 个人尝鲜者 |
| Tier 2 | Pro / Business | 主力挣钱 tier | 真实付费单人/小团队 |
| Tier 3 | Team / Enterprise | 高 ACV / expansion | 团队 + 高阶需求 |

### Free vs Trial vs Freemium（按 ACV 选）

| ACV | 推荐定价模型 | 为什么 |
|---|---|---|
| <$50/mo | **Freemium** | LTV 比 trial 高 ~2x（ProfitWell 36 月 cohort） |
| $50-500/mo | **14-day free trial** | 比 freemium 转化高 40-60%（ProfitWell 2025） |
| $500+/mo | **Reverse trial** 或 **PLG-to-sales** | self-serve 先跑，sales 后介入 |
| >$5000/mo | **Demo + custom quote** | 但要有 free tier 给 bottom-up adoption |

### 美国定价锚点（Chinese founder 常犯错）

**Anchoring 至关重要**：

- $5 / $15 / $49 = "cheap / offshore / low quality" signal（尤其打美国 B2B）
- $29 / $79 / $199 = "serious product" signal，即使产品相同
- $99 / $299 / $999 = "this is for serious businesses" signal

**常见价格测试结果**：把价格翻倍，收入**不变或上升**。因为：
- 低价吸引 low-LTV、高 support cost 用户
- 美国 B2B 买家把"便宜"等同于"不可靠"
- 高价筛出严肃买家，activation 反而更好

**Chinese founder 心法**：用 **US-native 心理价格** 做锚，不要用国内价格 × 7 汇率。

### Annual Discount

- 15-20% 是 convention
- "2 months free"（~17%）是最常见 anchor
- 更深的 annual discount 通常是 cash flow 信号（公司需要现金）

### Usage-based vs Seat-based（2026 年混合是默认）

- 77% 的 >$100M SaaS 2026 年有 usage-based 成分
- **AI 产品必须是 usage-based**（否则 inference cost 爆炸）
- 混合模型（seat + usage）是 2026 默认

**典型 AI 产品定价**：
- Seat: $29/user/mo
- 包含: 1000 AI queries
- 超出: $0.05/query

### Free tier 给多少

- 太慷慨 → 无升级 pressure（Evernote 死于此）
- 太吝啬 → 无 activation（Figma 早期的反面教材）
- 默认：**20-40% 的核心功能**

## 二、激活（Activation & Aha Moment）

### 核心基准

- **首周 activation rate < 40%** → 绝对不加流量，先修 onboarding
- **Time-to-value 目标**：<5 分钟见 aha moment（若 >15 min，流失率暴涨）
- **Aha moment = 用户第一次真正体验到核心价值的动作**
  - Canva: 导出第一张图
  - Slack: 发第一条 message 在第一个 channel
  - Linear: 创建第一个 issue
  - Calendly: 收到第一个 booking

### Onboarding 5 阶段 email sequence

行为触发 > 时间触发。

1. **Welcome + 60-second quickstart**（注册后 <10 分钟发）
2. **Aha moment 教程**（Day 1-2）— 专注在一个"核心动作"上
3. **Single most valuable feature deep-dive**（Day 3）— 不要列所有功能
4. **Social proof + customer story**（Day 5）
5. **"Stuck? reply to this"创始人 check-in**（Day 7）— 真人回复
6. **Power-user tips / template**（Day 10）
7. **Upgrade trigger email**（Day 13, trial 结束前，或第一次 usage milestone）

### 激活设计的 3 原则

1. **减少 field**：注册只要 email（用 OAuth 更好）
2. **Pre-fill demo data**：新用户进来看到的不是空 dashboard，是 sample data
3. **Progress indicator**：告诉用户"3 steps to your first [outcome]"

## 三、留存 & 扩张

### North Star Metric（NSM）

按产品 archetype 选：

| 产品类型 | 推荐 NSM |
|---|---|
| PLG self-serve SaaS | Weekly Active Teams |
| Dev tool | Monthly Active Developers creating X |
| Consumer AI | Weekly sessions × retention |
| API / infra | Successful API calls per paying customer |
| Marketplace | GMV |
| Community / content | Weekly engaged users |

**NSM 选择原则**：
- 是 leading indicator（先于 revenue 变化）
- Revenue 不是好 NSM（是 output）
- 必须是单一指标，不是 composite

### Cohort Retention

- 按 signup week / month 分组
- 追 W1 / W4 / W12 retention
- Retention 曲线 **"Smile curve"**（先降后升）= PMF 信号

### Expansion 机制（NDR）

NDR (Net Dollar Retention) = (期初 MRR + expansion - churn - contraction) / 期初 MRR

- 行业标杆：100% = 不亏
- Best-in-class: 120%+
- **AI / usage-based 产品**可到 140%+（usage 自然增长）

**设计 expansion 的 3 种 mechanic**：
1. **Seat-based**：团队从 1 用户扩到 10 用户
2. **Usage-based**：用得多付得多
3. **Feature-gated**：某个 feature 解锁到更高 tier

### PLG Loops

让产品本身成为营销引擎：

- **团队邀请**（Figma: 我 share 给你 → 你必须注册才能看）
- **公开作品**（Canva / Notion：share link 带品牌）
- **Usage milestone**（"You've processed 1000 documents! Upgrade for more"）
- **Referral**（Dropbox 的经典 2GB for each referral）

## 四、归因（Cookieless Attribution）

2026 年客户端 tracking 基本废了（iOS 隐私 + cookie 死 + GDPR）。

### 可落地 6 层

1. **一手数据**：注册时加 field（用诱因拉真实答案：给个 free template / discount）
2. **Server-side tracking**：挽回 15-30% 丢失信号（主要西方场景）
3. **UTM + 专属短链 + 渠道 code**：最便宜最可靠
4. **"How did you hear about us?" 自报问卷**：⭐ 最重要的一条，2026 年最可靠
5. **优惠码归因**：每个 KOL / KOC / influencer / podcast 一个独立 code
6. **平民版 MMM**：Meta Robyn / Google Meridian 开源，需 18-24 个月周度数据

### "How did you hear about us" 实施

- 注册最后一步（不影响 conversion 的关键步骤后）
- Open-text field（不要 dropdown，用户会选错）
- Quarterly 手动分析一次（tag / group）
- 信号比任何自动归因模型都准

## 五、社区（Community as Moat）

### 什么时候建社区

- **YES**：workflow-centric 产品（peer knowledge 有价值）、ACV $50+、有 ≥500 engaged 用户
- **NO**：pure utility tool、solo-use product、pre-PMF

不要在 <500 活跃用户时建社区，死循环。

### 平台选择

| 平台 | 适合 | 不适合 |
|---|---|---|
| Discord | Dev tool / consumer AI real-time | Professional B2B |
| Slack | Professional B2B / paid community | Public growth |
| Circle | Paid / premium + course bundle | Free community |
| Skool（2025-2026 breakout）| Creator-led / coaching + gamification + payments | Pure product community |

### "Small high-context" vs "Big public" 的 tradeoff

**经验法则**：B2B 里 "paid + <500 members" 通常赢 "free + 10k members"。例：Lenny's Slack、MKT1、RevGenius。

### 社区的 3 个 KPI

- WAU / total ratio > 30%
- 每周 organic post / member count > 0.05
- DAU 中 founder 参与率 > 20%（你不在，社区凉）

## 六、Chinese founder PLG 常见错误

1. **定价太低**（$5/$15/$49 打美国 B2B → LTV 封顶）
2. **无 annual option**（只有 monthly，NDR 天生低）
3. **Request a quote** 给 self-serve 产品（直接劝退美国 SMB）
4. **无 free tier / trial**（美国用户不愿买没试过的 SaaS）
5. **Onboarding 没测过**（首周 activation 从未 instrument）
6. **无 expansion mechanic**（纯 seat-based 没 usage）
7. **归因全靠 GA4**（2026 年 GA4 数据已大幅失真）
8. **pricing 模糊**（"starting at $29" 没 annual、不说明 usage cap）
9. **Churn 没 instrument**（不知道谁在流失、为什么）
10. **No self-reported attribution**（不问 "How did you hear about us"）

## 完工标准

Layer 4 的 3 个硬指标：

- [ ] 3-tier pricing 明确，美国买家 30 秒内能看懂
- [ ] 首周 activation rate 已经 instrument，且 > 40%
- [ ] 有 NDR 追踪 + self-reported attribution 问卷

## 引用

- Patrick Campbell / ProfitWell / Paddle pricing benchmarks
- Kyle Poyar — Growth Unhinged newsletter
- Elena Verna — PLG / PLS
- Lenny Rachitsky — retention and onboarding
- Mixpanel — PLG metrics
- Corey Haines / SwipeWell — onboarding & activation
