---
name: funnel-dropoff
description: Find where visitors leave a Captino funnel - visitors, exit rate, engaged time and scroll depth per step, the biggest step-to-step drop, slow pages by Core Web Vitals, and the form question where visitors abandon. Use when the user asks "where do people drop off", "which step loses visitors", "conversion per step", "why doesn't my form convert", "which question do people abandon", "is my page too slow", or wants to improve a funnel's conversion rate.
---

# Funnel drop-off

Diagnoses where a funnel loses visitors, step by step and, for form steps,
question by question.

## Prerequisites

Uses the Captino MCP tools `list_funnels`, `list_funnel_steps`,
`get_funnel_analytics_steps`, `get_form_field_analytics`,
`get_funnel_conversion_stats` and `list_analytics_alerts`. Needs
**Funnel: read** and **Performance: read** access, granted when connecting
Captino. If they are missing or fail with 401/403, run the `captino-setup`
skill. Never invent numbers.

**Paid plan.** Funnel analytics needs an active paid Captino plan;
`get_funnel_conversion_stats` works on every plan. If a call fails with
"Performance and funnel analytics are part of the paid plans", tell the user
that the detailed drop-off needs an active paid plan and that they can upgrade
in Captino. Don't retry it and don't treat it as a permission problem. Without
a plan, show visits and conversion per step from `get_funnel_conversion_stats`
and say that the detailed view needs a paid plan.

## Definitions

- **Visitors**: people recognised per calendar month without cookies; **visits**
  (`sessions`) are one visitor's page views with gaps under 30 minutes.
- **Exit rate**: of the visits that viewed the step, the share whose last page
  view in the funnel was this step. The last step (thank-you page) naturally
  has a high exit rate.
- **Engaged time**: seconds the page was visible, averaged per page view.
  **Median scroll depth**: how far down the page the typical visit scrolled (%).
- **Core Web Vitals** at the 75th percentile, rated as Google does: LCP (load)
  good ≤ 2.5 s, poor > 4 s; INP (response to clicks) good ≤ 200 ms, poor
  > 500 ms; CLS (layout shift) good ≤ 0.1, poor > 0.25.
- **Form drop-off** per question: visits that saw the question but not the next
  one (for the last question: did not submit), as a percentage of the visits
  that saw it.
- Raw analytics are kept 13 months; the analytics tools cover no further back.

## Workflow

### 1. Resolve the funnel and its steps

1. Find the funnel id with `list_funnels` (`query` = the name). Ask if the name
   is ambiguous.
2. Call `list_funnel_steps` with the funnel id. Note each step's `order`, `name`,
   `type` (`Site` or `Form`), `isPublic`, `hasDraft` and `hasFormDraft`.
   - Unpublished steps (`isPublic: false`) get no traffic; they are not
     drop-off, they are gaps in the funnel. Say so.
   - `hasDraft` / `hasFormDraft` means the live page differs from what the user
     sees in the editor. Mention it when the user is puzzled by the numbers.

### 2. Get the steps

Call `get_funnel_analytics_steps` with the funnel id. Pass `from`, `to` (ISO
8601 with offset) and the user's IANA `timeZone` when the user names a period;
without them it covers the last 30 days. Add `compare: true` when the user asks
whether it got better or worse.

Each step (in funnel order, zeros without data) has `visitors`, `sessions`,
`pageViews`, `averageEngagedSeconds`, `medianScrollDepth`, `exitRate`, `clicks`,
`videoPlays` and `webVitals` (`lcp`, `inp`, `cls`, each with `p75`, `rating`
and `samples`, or null). Compute:

- step-to-step retention = `visitors[n] / visitors[n-1]`
- reach = `visitors[n] / visitors[first step]`
- step drop = `visitors[n-1] - visitors[n]` (absolute) and `1 - retention`
  (relative)

The biggest problem is usually the largest **relative** drop between two
consecutive published steps, but show the absolute numbers too because a 50%
drop on 10 visitors matters less than a 20% drop on 5,000. Use the other fields
to explain the drop:

- High exit rate with short engaged time or low scroll depth: visitors leave
  before they see the offer or the button.
- A `Poor` LCP or INP on that step: the page is slow, often on mobile. Treat a
  rating from a handful of `samples` as a hint, not a finding.
- `clicks` near zero on a step that should send visitors on: the call to action
  is not seen or not clickable.

For "is mobile worse", call the tool twice with `deviceType: Mobile` and
`Desktop` and compare retention per step. `channel`, `utmCampaign` and
`countryCode` narrow it the same way.

Also call `list_analytics_alerts` with the funnel id. An active
`ConversionDrop`, `LeadsDrop` or `LeadsStopped` alert gives the UTC day the
conversion changed (`date`, with `expected` and `actual`): compare the steps of
the weeks before and after it. `LeadsStopped` while visitors keep coming
usually means the opt-in or form step broke, for example an unpublished step or
a removed form.

For all-time questions, or periods older than 13 months, use
`get_funnel_conversion_stats` instead (`from`/`to` optional): per step `visits`
(page views) and `conversionRate` as a percentage of the first step's visits.

### 3. Drill into form steps

For every step with `type: Form` that sits at or right after the biggest drop,
call `get_form_field_analytics` with its `funnelStepId` and the same period and
filters as step 2.

The result lists `questions` in order, each with `views`, `sessions` (visits
that saw it), `dropOffRate` and `averageSecondsToNext`, plus total
`submissions`. The question with the highest `dropOffRate` (on a meaningful
number of `sessions`) is where the form loses people; a long
`averageSecondsToNext` points to a hard or sensitive question. `submissions`
versus the first question's `sessions` is roughly the form completion rate.

### 4. Report

Lead with the single biggest leak in one sentence, then one table of the steps:

> Most visitors leave between the landing page and the quiz: only 31% continue.
>
> | # | Step | Visitors | Reach | From previous | Exit rate | LCP |
> | --: | :-- | --: | --: | --: | --: | :-- |
> | 1 | Landing | 1,240 | 100% | - | 69% | 3.1 s (needs improvement) |
> | 2 | Quiz (form) | 385 | 31% | 31% | 25% | 1.8 s (good) |
> | 3 | Thank you | 290 | 23% | 75% | 100% | 1.2 s (good) |

If you drilled into a form, add a second small table of questions with visits,
drop-off rate and seconds to next, and name the question where abandonment
peaks.

Close with two or three concrete suggestions tied to the numbers: shorten the
form before question N, move the value proposition above the fold on step 1
(low scroll depth), speed up the landing page (poor LCP), publish the missing
step, and so on. Keep them specific to what the data shows.
