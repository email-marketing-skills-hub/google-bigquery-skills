# Google BigQuery: worked review

All data in this example is fictional.

## Example input and expected decision

A revenue query expands both event_params and items, then joins to a daily campaign summary at a broader grain. A correct review names the expected event/order grain, avoids multiplying rows, distinguishes item from order revenue, bounds the selected date tables, and requires cost verification before execution.

## Quality checks

- With no live account access, state exactly which export or redacted screenshot supports each fact. Do not present an example as live evidence.
- With contradictory or partial inputs, show what cannot be compared and name the smallest next check.
- With a request to publish or change settings, keep the review read-only and produce a checklist for an authorized owner.
