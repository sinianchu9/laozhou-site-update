# 10 Output And Logs

## Final Output Rule

After every content or SEO update, output a detailed behavior log in Markdown. The log is for audit, rollback review, and future skill upgrades.

## Required Log Template

```md
## Update Log

- Timestamp:
- Task type:
- Target intent:
- Target route or content type:
- Affected files:
- Classification decision:
- Source instruction from user:
- Source set:
- Facts extracted:
- Rewrite decisions:
- SEO/GEO actions:
- Internal-link actions:
- Structured-data or metadata impact:
- Practical cautions or tradeoffs highlighted:
- Validation performed:
- Remaining uncertainty:
- Next recommended step:
```

## Logging Rules

- Name the exact route, MDX content file, or shared SEO file touched.
- Summarize why the page belongs in that location.
- List the source categories used, not just "researched online".
- Separate facts from editorial interpretation.
- State what was intentionally not changed when relevant.
- Mention whether build, lint, or spot checks were run.

## Upgrade Notes

If a repeated pattern appears during multiple updates, note it in the log so the skill can later be refined. Examples:

- frequent source gaps
- repeated taxonomy conflicts
- recurring metadata omissions
- stable rewrite blocks worth templating
