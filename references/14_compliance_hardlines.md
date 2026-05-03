# 14 Compliance Hardlines

> 本文件是Skill系统的第一层（法规层）。所有内容创作必须先通过这里的硬线，才能进入质量评估。
> 规则来源：Google Spam Policies、Helpful Content System、Quality Rater Guidelines、百度低质标准、Princeton GEO研究。

---

## 反作弊三道防线

### 防线1：规模化内容滥用 (Scaled Content Abuse)

通过AI或人工生成大量近似意图/价值的页面，谋求扩张覆盖或操纵排名。Google 2024-2026核心更新对此类行为的打击力度持续加大。

**检测与执行规则：**

- **同一意图不拆多页** — 两个页面如果针对同一搜索意图，合并为一篇，不要分开写。判断标准：用户搜这个关键词时，两篇页面是不是都在回答同一个问题？
- **生成频率上限** — 全站每日新增文章不超过3篇，每周不超过15篇。模拟自然站点的生长曲线，避免触发批量生成信号。
- **模板结构检测** — 如果连续3篇文章出现相同的section标题模式（如每篇都是"概述→优势→劣势→结论"），下一篇必须打破这个模式。结构重复是AI批量生成的最强信号。

> 参考：Google Spam Policies — Scaled Content Abuse

### 防线2：声誉滥用 (Reputation Abuse)

利用站点在某一领域建立的权威，去覆盖超出专业范围的无关主题以获取排名。

**检测与执行规则：**

- **语义距离检测** — 新主题与站点已有主题族（定义在 02_content_boundaries.md）的语义重叠度不得低于40%。低于40%意味着跨界，不要发。
- **YMYL特别规则** — 涉及金融（USDT购买、支付）、安全（VPN、隐私）、法律的话题，发布前必须确认E-E-A-T信号到位：作者署名、来源标注、风险声明三项缺一不可。
- **不跨界** — 本站核心领域是域名/VPS/VPN支付基础设施。不写健康、法律咨询、金融投资策略。可以写"用USDT买域名安不安全"，不能写"USDT值不值得投资"。

> 参考：Google Quality Rater Guidelines — Reputation Abuse; 百度权威性解读

### 防线3：过期域名与内容操纵 (Expired Domain & Content Manipulation)

通过非正常手段获取排名优势的行为。

**硬性禁止：**

- 不购买过期域名做301跳转传递权重
- 不在页面中隐藏文字或链接
- 不做doorway pages（为同一产品创建多个落地页指向同一目标）
- 不做关键词堆砌 — Princeton GEO研究实测：关键词堆砌在Perplexity上比不优化还差10%，AI系统靠语义理解不靠关键词匹配

> 参考：Google Spam Policies — Doorway Pages, Hidden Text, Cloaking

---

## Helpful Content 自审清单

每篇页面上线前必须逐项过。任一问题回答"否"，页面不可发布。

| # | 自审问题 | 通过标准 |
|---|---------|---------|
| 1 | 这篇页面是否为真实读者解决了一个具体问题？ | 不是为了凑关键词而存在 |
| 2 | 去掉这篇文章后，互联网上是否缺少了某些信息？ | 有增量价值，不是现有信息的排列组合 |
| 3 | 读者看完后是否知道下一步该做什么？ | 有明确的行动指引或判断，不是更困惑 |
| 4 | 这篇文章是否有第一手经验或独到见解？ | 包含竞品页面不容易看到的信息 |
| 5 | 如果搜索引擎不存在，这篇文章还有没有价值？ | 对直接访问的读者同样有用 |

> 参考：Google Helpful Content System — "people-first content" self-assessment
> https://developers.google.com/search/docs/fundamentals/creating-helpful-content

---

## 二次创作合规基线

本站以采集内容为基础进行二次创作。以下规则是创作流程的硬性底线：

### 禁止纯同义词替换

Skill必须执行"分析→解构→扩展"工作流，不是"阅读→改写"。只换说法不换内容 = 低质量改写 = 触发降权。

### 信息增益强制

每篇二次创作页面必须至少引入以下四维度之一的增量价值：

| 增益维度 | 执行方法 |
|---------|---------|
| 语义广度扩展 | 补充原始内容遗漏的2-3个相关子主题或长尾术语 |
| 视角转换 | 原文有绝对性陈述时，追问特定条件下的局限性或例外 |
| 受众细分 | 将宽泛的通用指南转化为针对具体场景的深度解析 |
| 数据与案例合成 | 引入具体数字、假设场景或宏观数据支撑关键论点 |

### 来源归属透明

在Schema中使用 `isBasedOn` 或 `citation` 属性标注采集源URL。这不是可选项——透明归属是二次创作的免死金牌，向搜索引擎传递"加工增值"而非"抄袭复制"的信号。

> 参考：Google patent US11354342B1（Information Gain评分机制）；Google Spam Policies — Paraphrasing

---

## 相似度安全阈值

相似度由语义向量距离衡量，不是文字重合度。即使每个词都换了，如果逻辑结构和上下文关系完全一致，算法依然判定为高度重复。

| 语义相似度区间 | 风险等级 | 应对策略 |
|--------------|---------|---------|
| 低于10% | 安全 | 理想状态，叙事结构已深度重组 |
| 10%-20% | 可接受 | 含不可替换的专有名词/产品名时正常；用isBasedOn标注不可改写部分 |
| 20%-30% | 边缘 | 触发二次重写循环：打乱段落顺序 + 引入更多增益信息 |
| 高于30% | 高风险 | 抛弃当前生成路径，重新执行深度解构 |

### 去重执行路径

1. **叙事逆向工程** — 原文从理论推导到案例，我们从极端案例切入逐步拆解出理论
2. **降维与升维** — 泛泛而谈的段落升维（提取深层原理）或降维（细化为微观操作步骤），彻底改变向量空间中的位置
3. **核心事实隔离** — 客观数据/政策名/时间剥离入表格，分析性文本完全重写
4. **结构重建** — 不保留原文段落顺序，按用户搜索意图重组

> 去重执行方法的详细指引见 06_article_rewrite.md

---

## 执行权重矩阵

各维度在整体合规中的相对权重。权重用于判断多篇内容优先改进哪个维度，以及分配审查精力。

| 维度 | 权重 | 来源 |
|------|------|------|
| 信息增益与去重 | 35% | Google patent US11354342B1; Princeton GEO (KDD 2024) |
| E-E-A-T与经验信号 | 25% | Google Quality Rater Guidelines 2022+ |
| 科学格式与提取优化 | 15% | Princeton GEO; AEO研究 |
| 网站语境与内链拓扑 | 15% | Topical Authority理论; Hub-Spoke架构 |
| 底层结构化代码与Meta | 10% | Schema.org; Google Rich Results |

---

## 与其他Skill文件的关系

- 本文件（14）是**法规层**：定义什么是绝对不能做的、什么必须通过
- `08_seo_geo.md` 是**标准层**：定义SEO/GEO技术规范和最佳实践
- `13_content_quality.md` 是**标准层**：定义客观质量评估框架（A-E五维度25指标）
- `09_quality_review.md` 是**验收层**：发布前逐项检查清单（包含本文件红线）

创作流程：**14（过法规）→ 13（达标准）→ 创作 → 09（验收）→ 发布**

---

## 研究来源汇总

| 来源 | 核心内容 | 链接 |
|------|---------|------|
| Google Spam Policies | 规模化内容滥用、声誉滥用、doorway pages、隐藏文字 | https://developers.google.com/search/policies/spam |
| Google Helpful Content | "people-first"自审标准、反AI生成操纵 | https://developers.google.com/search/docs/fundamentals/creating-helpful-content |
| Google Quality Rater Guidelines | E-E-A-T框架、YMYL要求、声誉滥用判定 | https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf |
| Google patent US11354342B1 | 信息增益评分机制 | https://patents.google.com/patent/US11354342B1 |
| Princeton GEO (KDD 2024) | 数据+41%、引用+30-40%、关键词堆砌-10% | https://arxiv.org/abs/2311.09735 |
| 百度优质内容指南 | 出身/颜值/内涵/口碑四维度 | https://ziyuan.baidu.com/college/articleinfo?id=2947 |
| 百度权威性解读 | 权威性评估对象是内容背后的主体 | https://pd.baidu.com/Knowledge/1252.html |
