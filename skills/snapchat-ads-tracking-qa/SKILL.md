---
name: snapchat-ads-tracking-qa
description: "Audit Snapchat Ads web event mapping, Snap Pixel and Conversions API deduplication from sanitized evidence."
---

# Snap Pixel and Conversions API QA

Work from a redacted export, a campaign brief or already authorized read-only reports. Do not ask for credentials or customer-level data. Review and recommend only; do not publish, change settings or send events.

## Workflow

Map business milestones to event names. Review sample shape and aggregate counts from Events Manager alongside independent order totals and consent behavior. For overlapping browser/server events compare the same event occurrence, not a per-user or per-session ID; consult Snap's event-specific docs, especially for purchase transaction/order matching. Separate transport success from deduplication and attribution. Do not send events or request user identifiers, order IDs, tokens or hashed customer data.

## Output

Return an event-by-source matrix, discrepancy hypotheses and an owner-run QA checklist.

[Official Snap reference](https://developers.snap.com/marketing-api/Conversions-API/Deduplication)
