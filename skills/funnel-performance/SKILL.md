---
name: funnel-performance
description: Analyze how Captino funnels perform - visitors, leads, conversion rate, bounce rate and revenue over a period, the change against the previous period, the trend over time, who is on the funnels right now, the funnel ranking, a head-to-head of two funnels, or the anomaly alerts on unusual days. Use whenever the user asks "how is my funnel doing", "which funnel performs best", "did traffic or leads go up", "anyone on my site right now", "compare funnel A with B", "anything unusual on my funnels", or any question about funnel numbers.
---

# Funnel performance

Answers questions about funnel traffic, leads and conversion using the Captino
MCP server.

## Prerequisites

Uses these Captino MCP tools: `list_funnels`, `get_funnel_analytics_summary`,
`get_funnel_analytics_timeseries`, `get_funnel_analytics_realtime`,
`list_analytics_alerts`, `list_funnel_performance`, `compare_funnels` and
`get_funnel_performance`.
They need **Funnel: read** and **Performance: read** access, granted when
connecting Captino. If the tools are missing or a call returns 401/403, run the
`captino-setup` skill instead of guessing. Never fabricate numbers; if a tool is
unavailable, say so.

**Paid plan.** Funnel analytics, `list_funnel_performance` and
`compare_funnels` need an active paid Captino plan; `get_funnel_performance`
works on every plan. If a call fails with "Performance and funnel analytics are
part of the paid plans", tell the user that this needs an active paid plan and
that they can upgrade in Captino. Don't retry it and don't treat it as a
permission problem. Without a plan, answer visits and opt-ins with
`get_funnel_performance` (row h) and say that the full report needs a paid
plan; don't rebuild other numbers from contacts or opt-ins.

## Definitions

Use these words the way Captino counts them, and say so when it matters:

- **Visitors**: people recognised per calendar month without cookies. Someone
  returning in another month counts again.
- **Visits** (`sessions`): page views of one visitor with gaps under 30 minutes.
- **Leads**: opt-ins plus form submits that created or joined a contact.
  **Conversion rate** = leads ÷ visitors, in percent.
- **Bounce rate**: visits with one page view and under 10 seconds engaged, as a
  percentage of visits. **Engaged time** is the time the page was visible,
  averaged per visit.
- **Opportunities, customers, revenue**: contacts that are now Opportunity or
  Customer and whose **first touch** (first tracked visit) falls in the period.
  Revenue is the sum of those customers' deal values. These are not deals
  closed in the period.
- **History**: raw analytics are kept 13 months. Only the time series reaches
  further back, from daily totals. Leads were recorded as analytics events only
  from the launch of funnel analytics, so leads and conversion are 0 before that
  even where opt-ins existed.
- **Alerts**: a daily check compares each active funnel's visitors, leads and
  conversion rate of the previous UTC day with the median of the same weekday
  in the four weeks before; funnels younger than three weeks are not checked.
  Kinds: `NoTraffic` and `LeadsStopped` (critical), `TrafficDrop` (warning,
  critical at a quarter of the usual level or less), `LeadsDrop` and
  `ConversionDrop` (warning), `TrafficSpike` (info). `expected` and `actual` are
  counts, or percent for `metric: ConversionRate`; `changePercent` is null when
  `expected` is 0. An alert stays active until someone dismisses it in Captino.

## Workflow

### 1. Resolve the funnel

- Ids are GUIDs. Never guess one. If the user names a funnel, call `list_funnels`
  with `query` set to the name and pick the match. If several match, list them
  (name, domain, active) and ask which one.
- Without a named funnel, the analytics tools cover all funnels of the account
  (omit `funnelId`). For "which funnel is best", go to ranking in step 3.
- Keep the `id`, `name`, `isActive` and `visitUrl` from the result. A funnel with
  `isActive: false` or `visitUrl: null` cannot receive traffic; mention this if its
  numbers are zero.

### 2. Resolve the period

Tools take `from` and `to` as ISO 8601 with offset (for example
`2026-09-01T00:00:00+02:00`), both inclusive. Pass the user's IANA time zone as
`timeZone` (for example `Europe/Copenhagen`) so days and weeks match their
calendar; it defaults to UTC. Without `from` and `to` the analytics tools use
the last 30 days.

| User says | Period |
| :-- | :-- |
| nothing / "recently" | last 30 days, ending today |
| "this week" | Monday of this week to today |
| "last week" | previous Monday to previous Sunday |
| "this month" / "last month" | first to last day of that month |
| "last 7 days", "since launch" | as stated; use `createdAt` from `list_funnels` for launch |

Always state the period you used in the answer.

### 3. Pick the tool for the question

| Question | Tool | Notes |
| :-- | :-- | :-- |
| a. How did funnel X (or the account) do | `get_funnel_analytics_summary` | `current` has visitors, sessions, pageViews, leads, conversionRate, averageEngagedSeconds, bounceRate, opportunities, customers, revenue. |
| b. Is it up or down | `get_funnel_analytics_summary` with `compare: true` | Adds `previous`: the same number of days right before the period. |
| c. Trend over time, best and worst days | `get_funnel_analytics_timeseries` | Points per day up to 31 days, per week (from Monday) up to 181 days, else per month, zero-filled. `compare: true` adds `previousPoints`, aligned by index. |
| d. Who is on the funnels right now | `get_funnel_analytics_realtime` | Last 30 minutes: visitors, page views, the step each visitor is on, their sources, page views per minute. Takes only `funnelId`. |
| e. Which funnel is best in a period | `get_funnel_analytics_summary` per funnel | Call it with each active funnel's `funnelId` (at most 10, ordered by all-time opt-ins from `list_funnels`) and rank by leads or conversion rate. |
| f. All-time ranking | `list_funnel_performance` with `rankBy` | `OptIns`, `UniqueVisits` or `AllVisits` (default). Names and values, no ids. |
| g. Funnel A vs funnel B | `compare_funnels`, or e. for a period | All-time visits and opt-ins for `leftFunnel` and `rightFunnel`. |
| h. Opt-ins before funnel analytics launched | `get_funnel_performance` | Daily visits (page views) and opt-ins from the opt-in records. |
| i. Anything unusual, any alerts | `list_analytics_alerts` | Active alerts by default, newest day first. `funnelId` for one funnel, `status: "All"` to include dismissed ones. |

For an overview of one funnel with no specific question, call a with
`compare: true` and c together for the default period. Whenever the period
reaches into the last few weeks, also call i (with the `funnelId` when there is
one) and mention the active alerts.

Narrow any analytics call to a source or audience with `channel`, `utmSource`,
`utmMedium`, `utmCampaign`, `deviceType` or `countryCode`. For where traffic
comes from, use the `traffic-sources` skill.

### 4. Interpret

- `conversionRate` and `bounceRate` are already percentages. Report changes in
  rates as percentage points, changes in counts as `(current - previous) /
  previous`. If `previous` is zero, report the absolute numbers instead.
- Few visitors make rates jumpy: 2 leads from 10 visitors is not a 20% funnel to
  copy. Say when a number rests on a small sample.
- In the time series, points with `fromDailyTotals: true` are older than the 13
  months of raw data: their visitors and visits are sums of daily counts, so
  don't compare them with recent points as if they were the same measure, and
  note `rawDataFrom`.
- Leads at 0 for a period with opt-ins in `get_funnel_performance` means the
  period is older than the 13 months of raw data (the daily totals before that
  may not count leads), not that nobody signed up.
- Older tools count differently: `get_funnel_performance`, `list_funnel_performance`
  and `compare_funnels` report visits as page views and unique visits as monthly
  visitors, and all-time counters on `list_funnels` cover the funnel's whole life.
  Don't mix them with analytics numbers in one table without labelling.
- An alert judges one day against that weekday's usual level, so it can flag a
  day that a weekly or monthly total hides. A spike is usually good news (a post
  or campaign took off; `traffic-sources` shows which). `NoTraffic` and
  `LeadsStopped` often mean something broke: an unpublished step, a domain
  problem, a broken form or a stopped campaign.

### 5. Report

Lead with the answer in one or two sentences, then one compact table. Example:

> Spring Campaign got fewer visitors than the week before but converted better.
>
> | Metric (1-7 Sep vs 25-31 Aug) | This period | Previous | Change |
> | :-- | --: | --: | --: |
> | Visitors | 412 | 530 | -22% |
> | Leads | 38 | 31 | +23% |
> | Conversion rate | 9.2% | 5.8% | +3.4 pp |
> | Bounce rate | 41% | 47% | -6 pp |

List active alerts between the lead and the table, critical first, one line
each, for example "Critical: no visitors on Free consultation on 28 Nov (usually
42)". Alerts can only be dismissed in Captino, not with these tools.

End with at most two concrete observations (for example the day traffic dropped,
or that the funnel is inactive). Offer the `funnel-dropoff` skill when the
conversion rate is the problem, and `traffic-sources` when the question is which
channel or campaign drove the change.
