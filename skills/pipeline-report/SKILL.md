---
name: pipeline-report
description: Build a Captino account overview - pipeline counts and deal value, visitors, leads and conversion vs the previous period, new customers and revenue by channel, best funnels, and plan usage against limits. Use when the user asks for a "weekly report", "status update", "how is the account doing", "summary of my funnels and leads", "monthly overview", "where did this month's customers come from", or "am I close to my plan limits".
---

# Pipeline report

Assembles a one-page account report from several Captino MCP tools.

## Prerequisites

Uses `get_contact_pipeline_stats`, `list_funnels`, `get_funnel_analytics_summary`,
`get_funnel_analytics_sources`, `get_subscription` and `get_subscription_usage`.
Needs read access to **Contact**, **Funnel**, **Performance** and
**Subscription**, granted when connecting Captino. Sections whose tools are
missing are skipped with a one-line note; do not fabricate them. Run the
`captino-setup` skill if nothing is available.

**Paid plan.** Funnel analytics needs an active paid Captino plan; pipeline,
funnel list and subscription work on every plan. If an
analytics call fails with "Performance and funnel analytics are part of the
paid plans", don't retry it and don't rebuild traffic or lead numbers from
other tools. Drop the analytics sections, say in the headline that they need an
active paid plan and that the user can upgrade in Captino, and report the rest.

## Period

Default is the last 7 days ending today (a weekly report). "Monthly" means the
last 30 days or the calendar month the user names. State the period at the top.
Dates go to the tools as ISO 8601 with offset; pass the user's IANA time zone
as `timeZone` to the analytics tools so days match their calendar.

## Definitions

- **Pipeline** (`get_contact_pipeline_stats`) is a snapshot of all contacts
  now, not of the period.
- **Visitors** are recognised per calendar month without cookies; **leads** are
  opt-ins plus form submits that created or joined a contact; **conversion
  rate** = leads ÷ visitors.
- **Opportunities, customers, revenue** in the analytics tools are contacts that
  are now Opportunity or Customer and whose **first touch** (first tracked
  visit) falls in the period, attributed to that first visit's source. Revenue
  is the sum of those customers' deal values. Label them "new this period by
  first touch" so they are not read as deals closed in the period.

## Data collection

Run these calls; they are independent, so make them together.

1. `get_contact_pipeline_stats` → `contacts`, `leads`, `opportunities`,
   `customers`, `lost`, `totalValue`.
2. `list_funnels` with `orderBy: "optIns"`, `descending: true`,
   `itemsPerPage: 100` → per funnel `id`, `name`, `isActive`, `visitUrl`,
   all-time `uniqueVisitors`, `pageviews`, `optIns`, `formResponses`.
3. `get_funnel_analytics_summary` with the report period and `compare: true` →
   `current` and `previous`: visitors, sessions, leads, conversionRate,
   bounceRate, opportunities, customers, revenue for the whole account.
4. `get_funnel_analytics_sources` with `groupBy: "Channel"` and the report
   period → per channel visitors, leads, conversionRate, opportunities,
   customers, revenue.
5. `get_subscription` and `get_subscription_usage` → plan `state`
   (`None`, `Active`, `Trialing`, `Inactive`), trial and period dates,
   and for funnels, custom domains and contacts: `used`, `limit`,
   `remaining`, `isLimitReached`, plus `nextTier`.

Then, for the top funnels by all-time opt-ins (at most 5, only active ones),
call `get_funnel_analytics_summary` with the funnel's `funnelId`, the report
period and `compare: true` for the change per funnel.

## Report layout

Keep it to what fits on one screen. Use these sections, drop any that is empty.

**Headline** (2 sentences): the most important movement, for example leads up
or down against the previous period, and any limit that is reached.

**Traffic and leads**: one table with visitors, leads, conversion rate and new
opportunities, customers and revenue, this period vs previous, with change.
Rates change in percentage points.

**Where it came from**: the channels with visitors, leads, customers and
revenue, largest first; at most 6 rows, the rest summed as "Other". Leads count
under the source of the visit they signed up in, customers under their first
touch, so one person can appear under two channels; don't divide one by the
other per channel.

**Pipeline**: one table, one row per stage, plus total deal value. Add win rate
= `customers / (customers + lost)` when both are non-zero.

**Funnels this period**: table of the top funnels with visitors, leads,
conversion rate, and change vs the previous period. Flag inactive funnels or
funnels with `visitUrl: null` (nothing published) separately; they are not
"low traffic", they are off.

**Subscription**: plan name and state, used/limit for funnels, domains and
contacts. Call out `isLimitReached: true` explicitly: contacts over the limit
are hidden from lists, and new funnels or domains cannot be created. Mention
`nextTier` by name only when a limit is reached or within 10%. If `state` is
`Trialing`, give the trial end date.

**Suggested next steps** (max 3 bullets), each tied to a number above: review
N pending leads, look into the funnel whose conversion rate fell, put more into
the channel that brings customers, upgrade before the contact limit hides more
sign-ups. Point to the `funnel-dropoff`, `traffic-sources` or `leads` skills
where they help.

Numbers go in tables, not prose. Label all-time counters as all-time so they
are not read as period numbers. Leads and conversion can be 0 for days older
than the 13 months of raw analytics data; say so if the previous period falls
before that rather than reporting a jump.
