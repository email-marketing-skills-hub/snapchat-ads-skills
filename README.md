# Snapchat Ads – Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Snapchat Ads skills by Automations.app](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 Snapchat Ads skills for campaign planning, vertical creative, targeting, pacing, Snap Pixel and Conversions API QA, reporting, testing, and optimization. Start with a redacted export, a campaign brief or an already authorized read-only report. No account connection is required. The skills don't make account changes or send tracking events.

## Install

```bash
unzip snapchat-ads-skills.zip
claude --plugin-dir ./snapchat-ads-skills
```

Or clone the repo:

```bash
git clone https://github.com/email-marketing-skills-hub/snapchat-ads-skills.git
claude --plugin-dir ./snapchat-ads-skills
```

Try `/snapchat-ads-skills:snapchat-ads-weekly-optimization`. Other [Agent Skills](https://agentskills.io/specification) hosts can install complete folders from `skills/` using their documented process.

## Try it

> Compare the last two complete weeks in this Snapchat Ads export. Explain whether CPA moved because of CPM, swipe rate or post-swipe conversion. Flag any attribution mismatch and give me one test to run next.

See the [worked example](examples/weekly-optimization.md).

## Skills

| Skill | Best for |
| --- | --- |
| [Objective and campaign plan](skills/snapchat-ads-campaign-planning/SKILL.md) | Turn a business goal into a Snapchat Ads campaign brief with an objective, ad-set optimization goal, KPI, and landing experience. |
| [Vertical creative and formats](skills/snapchat-ads-creative-direction/SKILL.md) | Draft or review Snapchat Ads creative, hooks, scripts and format choices for mobile-first ads. |
| [Audience and overlap review](skills/snapchat-ads-audience-review/SKILL.md) | Review Snapchat Ads ad-set audiences for overlap, prospecting, retargeting and test design. |
| [Delivery, pacing and bidding](skills/snapchat-ads-pacing-and-bidding/SKILL.md) | Diagnose Snapchat Ads underspend, pacing or poor cost per result without changing campaigns. |
| [Snap Pixel and Conversions API QA](skills/snapchat-ads-tracking-qa/SKILL.md) | Audit Snapchat Ads web event mapping, Snap Pixel and Conversions API deduplication from sanitized evidence. |
| [Performance reporting and attribution](skills/snapchat-ads-reporting-audit/SKILL.md) | Analyze Snapchat Ads performance exports, reconcile attribution differences and calculate weighted KPIs. |
| [Split-test design and analysis](skills/snapchat-ads-split-test/SKILL.md) | Plan or interpret a Snapchat Ads split test for creatives, audiences, placements or goals. |
| [Commerce catalog and Collection Ads](skills/snapchat-ads-commerce-catalog/SKILL.md) | Review Snapchat Ads commerce feed health, Collection Ads concepts and product-level results. |
| [App installs and downstream measurement](skills/snapchat-ads-app-measurement/SKILL.md) | Review Snapchat Ads app acquisition, install-to-event funnel and app attribution setup from aggregate reports. |
| [Mobile destination and conversion handoff](skills/snapchat-ads-landing-page-qa/SKILL.md) | Review a Snapchat Ads landing page, deep link or lead path for message match and conversion friction. |
| [Read-only Ads API report planning](skills/snapchat-ads-api-report-plan/SKILL.md) | Draft Snapchat Marketing API reporting requests and check stats grain, windows, pagination and spend units. |
| [Weekly optimization review](skills/snapchat-ads-weekly-optimization/SKILL.md) | Write a Snapchat Ads optimization report with ranked actions for creative, budget, measurement and conversion performance. |

Independent skills pack. Not affiliated with or endorsed by Snap Inc.
