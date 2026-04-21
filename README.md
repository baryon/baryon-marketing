# baryon-marketing · 海外软件营销 Skill

> 一个用于 Claude Code / Claude.ai 的 Agent Skill，帮**中国创始人 / 独立开发者 / AI 产品作者**按 **"定位地基 + 单仁四步（抢入口 × 做传播 × 建信任 × 促成交）"** 做**海外软件**营销：从对话采集现状 → 诊断链路断点 → 输出 HTML 营销画布 + Markdown 30/90 天计划 + Dunford 定位陈述。

---

## 这个 Skill 解决什么问题

你是一个中国技术背景的创业者 / 独立开发者 / AI 产品作者，在做面向**海外英文市场**的软件产品（SaaS / indie app / dev tool / Chrome extension / MCP server / mobile app）。

你可能遇到：
- "Landing page 转化率很低，不知道是定位问题还是渠道问题"
- "Product Hunt 准备发布，不知道怎么准备"
- "想让 ChatGPT / Perplexity 推荐我的产品（GEO），不知道从哪下手"
- "我发了几百条 Twitter，但涨粉和注册都不动"
- "定价不知道怎么定，感觉 $19/mo 像是便宜货又怕 $99 贵"
- "我的 AI 产品该怎么做差异化定位，别人也是 AI 产品"
- "产品卖不出去，但我不知道问题到底在 5 层里的哪一层"

这个 Skill 会一步步帮你诊断，不堆通用建议。

---

## 边界声明

**只适用**：海外英文市场的软件产品（SaaS / indie SaaS / AI 产品 / dev tool / Chrome extension / mobile app / MCP server）。

**不适用**：
- ❌ 国内营销（私域 / 抖音 / 小红书 / 公众号 / 直播带货 / KOL 种草）
- ❌ 实体行业（餐饮 / 美业 / 零售 / 教育培训 / 线下服务）
- ❌ PMF 前 idea 验证（请先用 **yitang-startup** skill 做创业准备）

---

## 触发条件

当你对 Claude 说出以下任意一种意图时，会自动触发：

- "我要出海 / 做海外软件 / 做 overseas SaaS"
- "Product Hunt 怎么发 / PH launch"
- "Show HN 怎么写 / Hacker News 发布"
- "build in public / Twitter/X 营销 / LinkedIn 营销"
- "独立开发者推广 / indie hacker 营销"
- "SaaS 营销 / SaaS 定位 / positioning"
- "SEO for SaaS / 程序化 SEO / pSEO"
- "让 ChatGPT 推荐我 / GEO 怎么做 / AI 搜索优化"
- "MCP server 分发 / 给 AI agent 做营销"
- "Chrome Store / App Store 怎么推 / ASO"
- "Dev tool 推广 / DevRel / 开发者营销"
- "landing page 转化率低 / 定价怎么定 / 3-tier pricing"

---

## 工作流程

```
Phase 0  讲清楚"海外软件营销 = 定位 + 四步 = 5 层链路"  ← 必过
   ↓
Phase 1  Q&A 采集（每层 2 题，共 10 题）
         定位 → 入口 → 传播 → 信任 → 成交
   ↓
Phase 2  双轴诊断：5 层亮灯 + 常见 Pattern 定位
         输出"一句话断点诊断 + 3 个优先动作"
   ↓
Phase 3  生成 v0.1 交付物
         ├─ 📊 HTML 可视化营销画布
         ├─ 📝 Markdown 30/90 天行动计划
         └─ 🎯 Dunford 定位陈述一页纸
   ↓
Phase 4  持续迭代（带真实数据回来更新，v0.2 → v0.3）
```

---

## 框架说明：定位 + 单仁四步

### Layer 0 · 定位地基（新增层，最关键）

来自 **April Dunford** *Obviously Awesome*。90% 海外软件失败在这一层。用 5 要素（替代品 / 独特能力 / 价值+证据 / ICP / 品类）钉死定位，其他 4 层才有意义。

### Layer 1-4 · 单仁四步

来自《访谈：单仁谈营销底层逻辑》(`shanren.md`)：

- **Layer 1 · 抢入口**：判断新平台、新流量池、新媒介
- **Layer 2 · 做传播**：精准触达目标客户
- **Layer 3 · 建信任**：案例、口碑、创始人、媒体、真实数据
- **Layer 4 · 促成交**：销售承接、转化设计、交易闭环

> 单仁原话：**"短期可以骗过算法，骗不过真实买家。"**
> 在 AI 时代，这句话比任何时候都正确。

---

## 文件结构

```
baryon-marketing/
├── SKILL.md                            ← 入口 / 工作流 / 触发条件 / 红线
├── README.md                           ← 你正在读
├── methodology/
│   ├── 01-positioning-foundation.md    ← Layer 0: Dunford + JTBD + wedge + 12 题诊断
│   ├── 02-entry-channels.md            ← Layer 1: PH/HN/Reddit/X/LinkedIn/SEO/GEO/GitHub/Newsletter/Podcast
│   ├── 03-content-as-wedge.md          ← Layer 2: Hero content + pSEO + teach-first
│   ├── 04-trust-authority-stack.md     ← Layer 3: 创始人 IP + 原创数据 + G2 + docs
│   ├── 05-plg-conversion.md            ← Layer 4: Pricing + activation + 归因
│   └── 06-ai-era-geo.md                ← AI 时代: GEO + MCP + Chinese founder 出海坑
├── templates/
│   ├── marketing-canvas.html           ← HTML 营销画布（一图速览，打印友好）
│   ├── marketing-plan.md               ← Markdown 30/90 天行动计划（checkbox + 表格）
│   └── positioning-statement.md        ← Dunford 定位陈述一页纸
└── examples/
    └── example-ai-writing-saas.html    ← 虚构 AI 写作 indie SaaS "DraftSmith" 示例
```

---

## 输出产物对比

| 产物 | 什么时候用 | 特点 |
|---|---|---|
| **HTML 营销画布** | 周会对齐 / 贴墙 / 一图讲清楚 | 5 层堆叠 + 诊断灯 + 30 天动作 |
| **30/90 天行动计划书** | 持续执行 / 版本迭代 / checkbox | 结构化、含每周动作、KPI 追踪 |
| **定位陈述** | Landing rewrite / pitch / 对外沟通 | Dunford 一句话 + 5 要素展开 |

默认三件套一起生成，也可以只要画布或只要定位陈述。

---

## 安装

### 方式 1：直接 git clone 到本地 skill 目录

```bash
git clone <your-git-repo-url> ~/.claude/skills/baryon-marketing
```

### 方式 2：手动复制

将 `baryon-marketing/` 整个目录放到 `~/.claude/skills/` 下即可。

Claude Code 启动时会自动加载。

### 验证安装

打开 Claude Code，在 skill 列表里应能看到 `baryon-marketing`。或者直接说一句：

> "我有个 AI SaaS 要出海，帮我做营销计划"

看 Claude 是否主动调用本 Skill。

---

## 与 yitang-startup 的关系

两个 skill 互补、**弱耦合**：

- **yitang-startup**：PMF 前 / 创业准备 / 验证关键假设 → 输出商业计划书
- **baryon-marketing**：PMF 后 / 海外软件 / 做营销规划 → 输出营销计划

如果你已经用 `yitang-startup` 生成过商业画布，调用 baryon-marketing 时，Phase 0 会主动问你是否复用已有的 ICP / 替代品 / LTV 假设。

---

## 方法论来源致谢

本 Skill 综合了以下公开资源的思想：

**框架 spine**：
- **单仁**（访谈：营销的底层逻辑）— 四步框架：抢入口 × 做传播 × 建信任 × 促成交
- **April Dunford** — *Obviously Awesome*（定位 5 要素）
- **Bob Moesta** — Jobs-to-be-Done（挣扎时刻访谈）

**海外软件 GTM 实践派**：
- Lenny Rachitsky、Elena Verna、Kyle Poyar、Corey Haines（SwipeWell）
- Pieter Levels（nomadlist.com / @levelsio）、Marc Lou、Tony Dinh、Arvid Kahl、Daniel Vassallo
- Reforge（Andrew Chen、Brian Balfour、Wes Bush）
- Peep Laja、Wes Kao、Julian Shapiro、Packy McCormick

**渠道 / 算法知识**：
- Product Hunt 2026 algorithm、HN Show HN guidelines、Reddit self-promotion rules
- LinkedIn algorithm reports、X/Twitter 2026 algo changes
- Ahrefs / Moz / HubSpot SEO + pSEO 资料
- Anthropic MCP、OpenAI GPT Store、Vercel Agent Gallery

**AI 时代 GEO**：
- Frase / LLMrefs / Enrich Labs / Stackmatix / Profound / Otterly / AthenaHQ

Skill 的方法论组织、Phase 设计、诊断 SOP、Pattern 归类是本 skill 的原创。具体框架、案例、数据引用均在各 methodology 文件底部标注来源。

---

## 迭代与反馈

2026 年的渠道算法、GEO 工具、AI 产品生态变化极快。本 skill 数据**每 6 个月需复审**，尤其是：

- `02-entry-channels.md`（PH / X / LinkedIn 算法）
- `06-ai-era-geo.md`（GEO / MCP / agent 生态）
- `05-plg-conversion.md`（pricing 基准）

---

## 一句话总结

**2026 年海外软件营销赢家 = 定位钉死 + 2-3 个匹配渠道 ALL IN + 1-2 个 hero asset 撬动 + founder IP 与原创数据建信任 + 3-tier pricing 与 PLG 完成成交。**

短期可以骗算法，长期只有信任成交。
