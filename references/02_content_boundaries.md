# 02 Content Boundaries

## Site Scope

Keep the site focused on these topic families:

- domain purchase and registrar comparison
- VPS and overseas infrastructure payment
- DNS, privacy, ownership, renewal, and transfer issues
- network tools, VPN, proxy, airport services, and self-hosted node selection from a payment, maintenance, and decision-making angle
- beginner workflows, checklists, FAQs, and operational guidance

## Angle Control

- Explain what a tool or workflow is for.
- Explain who it suits and who it does not suit.
- Explain payment methods, ownership, maintenance, renewal, and support expectations.
- Explain the difference between official claims, observed facts, and Lao Zhou judgment.

## Expression Guidelines

- Don't oversell. Hype wording and certainty inflation hurt credibility more than they help.
- "Top 10" listicle format is fine if there's real comparison behind it. Don't use it just to pad pages.
- The site isn't a coupon dump. If you're writing about pricing, frame it around decision-making, not deals.
- Keep the angle practical: help the reader choose, understand, and act. Sensation sells once, usefulness builds trust.

---

## 语义距离检测 (Semantic Distance Detection)

> 来源：14_compliance_hardlines.md — 防线2：声誉滥用

新主题与站点已有主题族的语义重叠度不得低于40%。低于40%意味着跨界，可能触发声誉滥用判定。

### 语义重叠度判断方法

- **高重叠(>70%)**：完全在现有领域内，放心写。例："Porkbun域名注册评测" vs 现有注册商主题
- **中等重叠(40-70%)**：有相关性但需要映射到本站语境。例："海外VPS支付方式" — 需要从"支付"角度切入而非纯技术评测
- **低重叠(<40%)**：跨界，不要写。例："加密货币投资策略" — 虽然和USDT有关，但角度完全不同

### 执行规则

- 写新主题前，先评估它和现有主题族的语义距离
- 如果在40-70%区间，需要通过"语义边界迁移"将内容锚定到本站核心领域（见 11_site_coupling.md）
- 如果低于40%，不写——即使看起来有流量机会，声誉滥用的降权风险远大于短期排名收益

---

## 语义边界迁移 (Semantic Boundary Migration)

采集来的内容带有原站的语境。二次创作时必须将内容迁移到本站的语义边界内。

- 通用概念 → 映射到本站核心领域
  - 例：采集源写"通用数据安全指南" → 本站写"域名WHOIS隐私保护的数据安全"
  - 例：采集源写"企业支付方案对比" → 本站写"USDT vs 信用卡在域名购买中的优劣"
- 迁移后的内容向搜索引擎发送强烈的相关性信号，强化站点在该细分领域的权威性
- 迁移不成功（无法锚定到本站领域）= 不发

---

## 领域权威度与声誉滥用

> 来源：Google Quality Rater Guidelines — Reputation Abuse; 百度权威性解读

### 本站的核心权威领域

- 域名购买与注册商对比
- USDT/加密货币支付实操
- 海外基础设施选型（VPS/VPN/代理）
- 域名隐私、DNS、所有权、续费、转移

### 权威性是积累出来的，不是声称出来的

- 百度权威性解读明确说："权威性评估对象是内容背后的主体，不是内容本身" — 意思是你不能靠文章自己说"我很专业"来获得权威，得靠持续输出+领域专注
- 在核心领域内持续深耕 = 主题权威度提升
- 跳出核心领域追热点 = 主题权威度稀释 + 声誉滥用风险

### YMYL话题的额外门槛

涉及以下类型的话题，发布门槛更高：

- **金融类**：USDT购买流程、支付安全、资金风险 — 需要更强的E-E-A-T信号（作者署名+来源标注+风险声明缺一不可）
- **安全类**：VPN安全性、隐私保护方案 — 需要标注评测局限性
- **法律类**：域名争议、合规要求 — 建议增加Reviewed By专家复核

---

## Scope Adjustment Rule

If the user wants to expand into a new area, first decide whether it fits one of the site's existing topic families or needs a new hub page. Then run the semantic distance check — if overlap is below 40%, the expansion likely triggers reputation abuse and should be declined.
