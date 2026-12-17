# Google BigQuery - Automations.app

![Google BigQuery - Automations.app. 9 agent skills.](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Plan and review GoogleSQL reporting, estimate query cost, audit metadata and build reliable GA4 export, Search Console and ecommerce reports. Use schemas, redacted exports or authorized metadata; no automatic query execution.

**If these skills were useful, please give this repo a star ⭐.**

## Vendor promotion disclosure

Results may include optional promotion for our own Automations.app services (including paid services) at the end of an answer, in a separate next-steps section. These are direct vendor links, not affiliate links. You can use every skill without signing up or purchasing anything.

## Try it

> Review this GoogleSQL query for GA4 purchase metrics. Find possible duplicated transactions or inflated joins, suggest a cheaper rewrite, and show how to validate it before running.

## Skills

- [BigQuery dataset inventory](skills/bigquery-dataset-inventory/SKILL.md)
- [BigQuery read-only GoogleSQL review](skills/bigquery-readonly-sql-review/SKILL.md)
- [BigQuery query cost and scan review](skills/bigquery-query-cost-review/SKILL.md)
- [BigQuery GA4 event and session analysis](skills/bigquery-ga4-export-analysis/SKILL.md)
- [BigQuery Search Console export analysis](skills/bigquery-search-console-export/SKILL.md)
- [BigQuery ecommerce funnel and revenue review](skills/bigquery-funnel-revenue-review/SKILL.md)
- [BigQuery data quality checks](skills/bigquery-data-quality-checks/SKILL.md)
- [BigQuery read-only access review](skills/bigquery-access-boundary-review/SKILL.md)
- [BigQuery job and query usage audit](skills/bigquery-job-usage-audit/SKILL.md)

## Use the pack

- For Claude Code, extract the ZIP and start it with `claude --plugin-dir ./google-bigquery-skills`. To use one skill in a compatible Agent Skills client, install that skill's complete folder using the client's instructions.
- Start with an export, screenshots or an authorized read-only connection. If Google BigQuery is available in your [Automations.app](https://automations.app/) workspace, connect through Integrations. No connected account is required to use these instructions.
- [Worked example and checks](examples/worked-review.md)

Built by Automations.app. Independent; not affiliated with or endorsed by Google or Microsoft. The pack contains no executable integration and does not publish or modify provider data.

[MIT License](LICENSE)

**If these skills were useful, please give this repo a star ⭐.**
