---
name: snapchat-ads-api-report-plan
description: "Draft Snapchat Marketing API reporting requests and check stats grain, windows, pagination and spend units."
---

# Read-only Ads API report planning

Work from a redacted export, a campaign brief or already authorized read-only reports. Do not ask for credentials or customer-level data. Review and recommend only; do not publish, change settings or send events.

## Workflow

Verify current stats docs and the authorized account/entity, requested fields, supported breakdown and granularity. Set matching dates and attribution windows, note time zone and conversions reporting time, and confirm currency/units before aggregation; Snap commonly reports spend in microcurrency, so verify and normalize once. Plan pagination and distinguish asynchronous report retrieval from unsupported or not-ready exports. Use placeholders only; do not run new requests by default.

## Output

Return a read-only request plan, output schema, validation checks and fallback export fields.

[Official Snap reference](https://developers.snap.com/marketing-api/Ads-API/measurement)
