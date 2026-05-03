# 11 Site Coupling

## Current Website Structure

Repository root:

- `L:\project\seo\usdt-domain-guide`

Main content surfaces:

- `content/guides/*.mdx`: evergreen guides, explainers, troubleshooting, checklists
- `content/registrars/*.mdx`: registrar reviews and comparison-ready brand evaluations
- `app/page.tsx`: homepage and broad-intent entry
- `app/usdt-buy-domain/page.tsx`: high-intent landing page
- `app/crypto-domain-registrars/page.tsx`: registrar summary landing page
- `app/about/page.tsx`, `app/contact/page.tsx`, `app/domain-privacy/page.tsx`, `app/usdt-domain-faq/page.tsx`: supporting trust and informational pages

Shared SEO assets:

- `data/site.ts`
- `lib/seo.ts`
- `app/layout.tsx`
- `app/sitemap.ts`
- `app/robots.ts`
- `app/llms.txt/route.ts`
- `components/json-ld.tsx`

Navigation and discoverability:

- `data/nav.ts`
- `components/site-footer.tsx`

---

## Coupling Rules

### Route Placement

- Add a guide when the intent is educational and evergreen.
- Add a registrar entry when the intent is brand-specific evaluation.
- Add or edit a static page only when the page is a site-level hub, conversion page, trust page, or tool page.

### URL And Slug Rules

- Keep slugs descriptive and intent-specific.
- Avoid creating a second route for nearly the same keyword unless the intent clearly differs.
- Prefer updating an existing page over fragmenting authority across duplicates.

### SEO Preservation Rules

- Do not remove global metadata support from `app/layout.tsx`.
- Do not break `buildMetadata` usage or site-wide canonical assumptions in `lib/seo.ts`.
- Keep sitemap generation aligned with actual crawlable routes.
- Keep `llms.txt` consistent with the main site sections.
- Preserve or improve JSON-LD blocks on important pages.

### Internal Link Rules

- New guides should link to relevant hubs and at least one adjacent guide.
- Registrar reviews should link back to registrar hub pages and relevant decision guides.
- Static hubs should surface the most important supporting articles.

### Update Decision Tree

1. If the request is a new evergreen question, add or update `content/guides`.
2. If the request is about one provider, add or update `content/registrars`.
3. If the request changes the site's promise, navigation, or crawl structure, inspect shared SEO assets.
4. If the request only changes writing quality on an existing route, preserve the route and strengthen the structure instead of moving it.

### Non-Breaking Update Rules

- Avoid deleting routes unless there is a replacement and redirect plan.
- Avoid changing route purpose without updating internal links and metadata.
- Avoid stuffing FAQ blocks where they do not help intent coverage.
- Avoid collapsing distinct user intents into one page if it weakens clarity.

---

## 主题簇架构 (Topic Cluster — Hub & Spoke)

> 来源：Topical Authority理论 — Google通过评估实体及其相互关系判断网站主题权重，而非孤立关键词

### 支柱页面与集群页面

| 角色 | 定义 | 本站示例 |
|------|------|---------|
| 支柱页面 (Pillar/Hub) | 覆盖一个宽主题的综合性页面，是该主题的权威入口 | "USDT购买域名完全指南""域名注册商对比" |
| 集群页面 (Spoke) | 深入覆盖该主题下某个细分问题的页面 | "Namecheap用USDT支付流程""Cloudflare域名注册体验""域名隐私保护值不值得开" |

### 执行规则

- 每个主题簇必须有1个支柱页面 + 2个以上集群页面
- 集群页面必须内链回支柱页面（向上赋权）
- 支柱页面必须链接到其下所有集群页面（向下分发）
- 集群页面之间应互相链接（横向关联），形成网状结构而非星状结构
- 新文章创建时，先判断它属于哪个主题簇，确保内链关系到位

### 当前主题簇识别

- **USDT支付簇**：支柱 = usdt-buy-domain；集群 = 各注册商USDT支付体验
- **注册商对比簇**：支柱 = crypto-domain-registrars；集群 = 各注册商评测
- **域名隐私簇**：支柱 = domain-privacy；集群 = 各注册商隐私保护对比
- **新手入门簇**：支柱 = homepage/faq；集群 = 各操作指南

---

## 内链智能织网 (Intelligent Internal Linking)

### 锚文本多样性规范

| 锚文本类型 | 示例 | 使用比例 |
|-----------|------|---------|
| 精确描述 | "用USDT在Namecheap购买域名的完整流程" | 40-50% |
| 语义相关 | "域名支付方式对比" | 30-40% |
| 行动导向 | "看看老周怎么选注册商" | 10-20% |

**禁止的锚文本**：`点击这里` `阅读更多` `了解更多` — 这些锚文本对目标页面没有任何语义支撑。

### 内链密度指导

- 每篇文章至少2-3个内链（向上到支柱 + 横向到相关集群）
- 长文(>2000字)可以到4-5个
- 不为了凑数乱加——每个内链都应该在叙述中自然出现，帮助读者深入理解

---

## 孤岛页检测 (Orphan Page Detection)

孤岛页面 = 没有任何内链指向它的页面。搜索引擎难以发现，权重为零。

### 检测规则

- 每篇新页面上线前，确认至少有1个现有页面链接到它
- 定期（每月）检查：站点所有页面是否都能从首页通过3次以内点击到达
- 如果发现孤岛页，优先在内链中添加入口，而不是删除页面

### 三点击法则

任何页面都应该能在3次点击内从首页到达。超过3次点击的页面：
- 爬虫抓取频率显著下降
- PageRank传递衰减
- 用户几乎不可能自然浏览到

---

## PageRank流向设计

内链不只是方便用户——它是PageRank在站内流动的管道。

### 核心原则

- **重要页面获得更多内链** — 支柱页面应该从最多集群页面获得链接
- **新页面需要被"领养"** — 新文章上线时，至少从2个已有页面获得内链
- **不要让权重泄漏** — 对外部链接使用合理策略，核心页面的外链不要太多

### 权重流向示例

```
homepage → pillar pages（3个支柱各获得首页链接）
pillar page → spoke pages（支柱链接到每个集群）
spoke pages → pillar page（集群回链支柱，赋权核心页）
spoke ↔ spoke（相关集群互链，网状加固）
```

---

## 语义边界迁移 (Semantic Boundary Migration)

> 来源：14_compliance_hardlines.md — 声誉滥用防线
> 采集来的内容带有原站的语境，二次创作时必须迁移到本站的语义边界内

### 执行规则

- 每篇文章创作时，必须明确它属于哪个主题簇
- 采集内容中的通用概念，要映射到本站的核心领域
  - 例：采集源写"通用数据安全指南" → 本站写"域名WHOIS隐私保护的数据安全"
  - 例：采集源写"企业支付方案对比" → 本站写"USDT vs 信用卡在域名购买中的优劣"
- 映射后向Google发送强烈的相关性信号，强化站点在该细分领域的权威性
- 如果映射后语义重叠度低于40%（与现有主题族），不要发——这是声誉滥用

---

## isBasedOn 来源归属

二次创作文章的内链和Schema中，应适当归属采集源：

- Schema中用 `isBasedOn` 属性标注原始URL（见 01_role_and_values.md）
- 正文中不需要逐条标注来源URL（那是学术引用，不是博客写法）
- 但关键数据的来源要在正文中说明（见 06_article_rewrite.md 引用格式）
