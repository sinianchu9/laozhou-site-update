---
name: laozhou-site-update
description: Use when updating the usdt-domain-guide website with new articles, refreshed landing pages, registrar reviews, SEO metadata, GEO structure, or content operations that must follow the Lao Zhou editorial standard. Apply it for topic selection, source collection, factual extraction, article rewriting, style control, route classification, internal-link planning, structured SEO/GEO updates, quality review, and audit-log output for every site update.
---

# Laozhou Site Update

Use this skill to keep website updates consistent with `laozhou.txt`, aligned with the site's current SEO structure, and auditable after every change.

## Workflow

1. Classify the update before editing anything.
   - Read [11_site_coupling.md](references/11_site_coupling.md).
   - Decide whether the task belongs to `guides`, `registrars`, static landing pages under `app/`, or shared SEO assets.
2. Load only the reference modules needed for the task.
   - Always read [01_role_and_values.md](references/01_role_and_values.md), [02_content_boundaries.md](references/02_content_boundaries.md), [08_seo_geo.md](references/08_seo_geo.md), [09_quality_review.md](references/09_quality_review.md), and [10_output_and_logs.md](references/10_output_and_logs.md).
   - Read [03_topic_selection.md](references/03_topic_selection.md) when the user wants a new topic or content expansion.
   - Read [04_source_collection.md](references/04_source_collection.md) and [05_collection_content_standard.md](references/05_collection_content_standard.md) before gathering facts.
   - Read [06_article_rewrite.md](references/06_article_rewrite.md) and [07_laozhou_voice.md](references/07_laozhou_voice.md) before writing or revising copy.
3. Collect and normalize facts.
   - If the user provides a source list, domain list, feed, folder, or article pool, treat that source set as the primary collection scope.
   - Prefer official sources, first-party product pages, documentation, policy pages, support articles, pricing pages, and verifiable changelogs.
   - Separate raw facts, inferred conclusions, and editorial advice.
4. Update the correct site surface.
   - Put evergreen educational articles in `content/guides/*.mdx`.
   - Put registrar evaluations in `content/registrars/*.mdx`.
   - Put conversion or summary landing pages in `app/<route>/page.tsx`.
   - Touch shared SEO files only when the site-wide structure actually changes.
5. Preserve the site's SEO topology.
   - Keep quick-answer blocks, tables, FAQ intent coverage, internal links, clear H2/H3 structure, and schema-friendly sections.
   - Do not remove existing crawlable routes, canonical logic, sitemap coverage, or JSON-LD support without replacing them correctly.
6. Run the quality gate.
   - Verify factual support, scope alignment, route placement, metadata impact, internal links, and user trust signals.
7. Output the behavior log.
   - Use the required template in [10_output_and_logs.md](references/10_output_and_logs.md) after every update.

## Site Map

Use these working assumptions unless the repository changes:

- Primary site: `L:\project\seo\usdt-domain-guide`
- Article library: `content/guides/*.mdx`
- Registrar review library: `content/registrars/*.mdx`
- Static pages and landing pages: `app/**/page.tsx`
- Shared metadata and SEO config: `data/site.ts`, `lib/seo.ts`, `app/layout.tsx`, `app/sitemap.ts`, `app/robots.ts`, `app/llms.txt/route.ts`
- Navigation and footer topology: `data/nav.ts`, `components/site-footer.tsx`

Read [11_site_coupling.md](references/11_site_coupling.md) before changing any of these areas.

## Operating Rules

- Keep the standard pragmatic, practical, and evidence-led.
- Prefer narrowing claims over making unsupported claims sound strong.
- Preserve or improve existing SEO/GEO structure when editing copy.
- If the source material is noisy or repetitive, normalize it before writing.
- If the user specifies a collection source, log whether the update followed it fully or partially.
- If a new route is added, check whether related navigation, sitemap, structured data, and internal links also need updates.

## References

- [01_role_and_values.md](references/01_role_and_values.md)
- [02_content_boundaries.md](references/02_content_boundaries.md)
- [03_topic_selection.md](references/03_topic_selection.md)
- [04_source_collection.md](references/04_source_collection.md)
- [05_collection_content_standard.md](references/05_collection_content_standard.md)
- [06_article_rewrite.md](references/06_article_rewrite.md)
- [07_laozhou_voice.md](references/07_laozhou_voice.md)
- [08_seo_geo.md](references/08_seo_geo.md)
- [09_quality_review.md](references/09_quality_review.md)
- [10_output_and_logs.md](references/10_output_and_logs.md)
- [11_site_coupling.md](references/11_site_coupling.md)
- [12_human_tells.md](references/12_human_tells.md)
