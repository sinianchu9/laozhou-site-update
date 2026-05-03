# 08 SEO GEO

## Core Principle

Improve retrieval and answerability without harming readability. The page should work for search engines, AI answer systems, and human readers at the same time.

---

## 页面SEO基础

每篇页面应该做到：

- **一个清晰的核心意图** — 一页解决一类问题，不要把不相关的话题塞进同一页。
- **核心答案靠前** — 读者和爬虫都不用翻半天。这是信息要求，不是格式要求——怎么放都行，但一定要放前面。
- **H层级清晰** — H1是页面主题，H2是大块，H3是细分。别跳级。清晰的层级对爬虫理解和AI提取都有帮助。
- **内链** — 链接到相关页面，帮读者深入，也帮爬虫理解站点结构。但不要为了凑数乱加。

---

## GEO 友好写法

AI回答系统（Perplexity、ChatGPT search等）更喜欢结构化、可提取的内容。以下做法有助于被AI系统引用：

### 数据和事实具体（影响力最强）

Princeton GEO研究(KDD 2024)在10,000条查询上测试了9种优化策略，发现以下三种效果最强：

- **加统计数据** — +41% AI可见度（Position-Adjusted Word Count），最强单一策略
- **引用来源** — +30-40% AI可见度；对排名靠后的页面有"拉平效应"（第5位页面+115%）
- **加权威引言** — +28% Subjective Impression

> 来源：Aggarwal et al., "GEO: Generative Engine Optimization", arXiv:2311.09735, KDD 2024

落地到我们写文章：
- "延迟130ms"比"延迟较低"好，有数字比没数字好
- 引用官方数据/研究报告时标注来源名称和链接
- 能加直接引言的地方加一句，比纯转述更有力

### 结构可提取（影响力高）

AI系统提取的是"段落"——30-60字的独立陈述块，不需要上下文也能理解。

- **对比表和清单**比纯段落更容易被提取。话题适合用表格/清单的话，优先用。
- **每个H2后先给直接答案**，再展开细节。AI系统扫描段首的频率是段中的5.8x。
- **问句式H2**（"什么是X""X安不安全""选哪个"）匹配用户搜索意图，也匹配AI系统的提取逻辑。不必每篇都用，但适合FAQ型内容时效果好。
- **FAQ区块**对Google AI Overviews尤其有效——带FAQPage schema的内容引用率比不带的高2.4x（Presence AI, 2026, 分析2000+被引用页面）

### 明确判断

AI系统更喜欢有明确结论的内容，而不是"看情况"式的水话。老周风格本身就偏判断明确——这是天然优势。

### 覆盖用户核心问题

页面最好能回答"是什么""能不能做""安不安全""选哪个""下一步干什么"。但这些不需要做成固定section，自然融入文章即可。

### 组合策略 > 单一策略

Princeton GEO研究发现：**流畅度优化+统计数据** 的组合比任何单一策略高5.5%+。引用来源和其他策略组合时平均提升31.4%——引用是乘数效应。

> 落地：不要只做一项优化。数据具体+引用来源+流畅可读，三项叠加效果最好。

### 反面信号：关键词堆砌无效

Princeton GEO研究显示，关键词堆砌（keyword stuffing）在Perplexity上比不优化还差10%。AI系统靠语义理解，不是关键词匹配。

---

## Google E-E-A-T 信号要点

Google的质量评估框架（Quality Rater Guidelines）核心维度：

| 维度 | 含义 | 落地到我们 |
|------|------|-----------|
| Experience | 第一手经验 | 老周的真实使用经历、踩坑记录 |
| Expertise | 专业能力 | 术语准确、技术细节正确、深度分析 |
| Authoritativeness | 权威性 | 被其他站点引用、在领域内持续输出 |
| Trustworthiness | 可信度 | 来源标注、风险明说、联系方式可找到 |

关键实操点：
- 每篇文章有作者署名
- 作者页面有真实背景介绍（不是一句空话）
- About页面和联系方式存在且可访问
- 关键声明有来源支撑
- YMYL话题（金融/健康/法律）需要更强的权威信号——我们涉及USDT购买属于金融类，要特别注意

> 来源：Google Search Quality Rater Guidelines; Creating Helpful, People-First Content
> https://developers.google.com/search/docs/fundamentals/creating-helpful-content

---

## 百度质量标准要点

百度用四个维度衡量内容质量，和Google E-E-A-T有对应关系：

| 百度维度 | 含义 | 对应E-E-A-T | 落地到我们 |
|---------|------|------------|-----------|
| 出身 | 生产者权威可信度 | Authoritativeness | 作者真实、领域专注、有认证 |
| 颜值 | 浏览体验愉悦度 | Experience | 排版清晰、图片高清、加载快 |
| 内涵 | 内容丰富度和专业度 | Expertise | 深度分析、逻辑完整、专业透彻 |
| 口碑 | 用户喜爱度 | Trustworthiness | 评论真实、有互动、被推荐 |

百度特别强调的低质信号（要避免）：
- 内容低质无价值：排版混乱、信息错误、夸大不实
- 低质采集：有采集痕迹
- 标题质量差：标题与内容不一致
- 过期信息：产品下架、信息过时仍展示

> 来源：百度搜索优质内容指南 https://ziyuan.baidu.com/college/articleinfo?id=2947
> 百度搜索页面质量标准 https://ziyuan.baidu.com/college/courseinfo?id=3428

---

## Schema 和结构化数据

对GEO影响最大的schema类型：

| Schema类型 | 适用场景 | 影响力 |
|-----------|---------|--------|
| `Article` + `Person` | 所有文章 | AI系统确认作者身份和内容类型的基础信号 |
| `FAQPage` | FAQ型内容 | 对Google AI Overviews引用率影响最大（~3x） |
| `HowTo` | 操作/步骤类内容 | 提升操作类内容的AI提取概率 |
| `Organization` | 品牌实体识别 | 帮AI系统理解你的品牌是什么 |

注意 `dateModified` 字段：AI系统用它判断内容新鲜度。不填=看起来过时。

---

## Metadata Rules

- Keep title and description aligned with real page intent.
- Preserve canonical correctness.
- Do not create duplicate-intent pages with near-identical target keywords.
- If a new static route is added, verify sitemap, metadata, and navigation implications.

## Trust Signals

- Show review method, update date, or author/editorial policy where appropriate.
- Attribute claims to first-party sources whenever practical.
- Make limitations explicit.

## Internal Linking

- Link upward to hub pages.
- Link sideways to closely related comparison or risk pages.
- Link downward to deeper how-to pages.
- Do not add random internal links just to increase count.

---

## 研究来源汇总

| 来源 | 核心发现 | 链接 |
|------|---------|------|
| Princeton GEO (KDD 2024) | 统计+引用+引言提升AI可见度30-40%；关键词堆砌-10% | https://arxiv.org/abs/2311.09735 |
| Google Quality Rater Guidelines | E-E-A-T框架、YMYL要求、Needs Met评分 | https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf |
| Google Helpful Content | "people-first"内容标准、反AI生成操纵 | https://developers.google.com/search/docs/fundamentals/creating-helpful-content |
| 百度优质内容指南 | 出身/颜值/内涵/口碑四维度 | https://ziyuan.baidu.com/college/articleinfo?id=2947 |
| Presence AI (2026) | 2000+页面分析：schema 2.4x、结构2.2x、新鲜度2.8x | https://presenceai.app/blog/llm-citation-optimization-12-strategies-ai-search-visibility-2026 |
| SEOJuice (2025) | 3+数据点/500字=4.1x Perplexity引用；5+外部引用=更多引用 | https://seojuice.com/blog/generative-engine-optimization-geo-mentioning-in-ai/ |
| NextGrowth (2026) | Perplexity平均引用21.87源/答案；ChatGPT 7.92源/答案 | https://nextgrowth.ai/geo-best-practices-ai-citations/ |
