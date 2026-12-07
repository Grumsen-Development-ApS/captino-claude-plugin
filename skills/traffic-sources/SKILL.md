---
name: traffic-sources
description: Find where Captino funnel visitors come from and what they become - visitors, leads and conversion per channel, referrer or UTM campaign, the customers and revenue each first-touch source brought, visitors by device, browser, country or screen size, and the results of tracked (UTM) links; also creates tracked links for campaigns, ads, newsletters and QR codes. Use when the user asks "where does my traffic come from", "which campaign brings the most leads", "which ads make money", "Facebook or Google", "UTM report", "mobile vs desktop", "how did my tracked links do", "make me a UTM link for my Facebook ad", or any question about channels or campaigns.
---

# Traffic sources

Answers which channels, websites and campaigns bring visitors, leads,
customers and revenue, and who the visitors are, using the Captino MCP server.
Also reports and creates tracked (UTM) links.

## Prerequisites

Uses the Captino MCP tools `list_funnels`, `get_funnel_analytics_sources`,
`get_funnel_analytics_audience`, `get_funnel_analytics_summary`,
`get_funnel_analytics_timeseries` and `list_tracked_links`, which need
**Funnel: read** and **Performance: read** access, and `create_tracked_link`
(with `list_funnel_steps` to pick a step), which needs **Funnel: write**. Access
is granted when connecting Captino. If the tools are missing or a call returns
401/403, run the `captino-setup` skill instead of guessing. Never fabricate
numbers; if a tool is unavailable, say so.

**Paid plan.** Funnel analytics and tracked links need an active paid Captino
plan. If a call fails with "Performance and funnel analytics are part
of the paid plans", tell the user that analytics needs an active paid plan and
that they can upgrade in Captino, then stop. Don't retry, don't rebuild the
numbers from contacts or opt-ins and don't treat it as a permission problem.

## Definitions

- **Source of a visit**: the channel, referrer and UTM parameters of the visit's
  first page view. Every visit counts under that one source.
- **Channel**: Captino sorts each visit from its ad click id (`fbclid`,
  `gclid` and others), UTM medium and source, then the referrer, into `Direct`,
  `PaidSocial`, `PaidSearch`, `OrganicSocial`, `OrganicSearch`, `Email`,
  `Referral` or `Other`.
- **Visitors**: people recognised per calendar month without cookies; someone
  returning in another month counts again. **Visits** (`sessions`) are one
  visitor's page views with gaps under 30 minutes.
- **Leads**: opt-ins plus form submits that created or joined a contact, counted
  under the source of the visit they happened in. **Conversion rate** =
  leads ÷ visitors, in percent.
- **Opportunities, customers, revenue** (first-touch attribution): contacts that
  are now Opportunity or Customer and whose first touch (first tracked visit)
  falls in the period, counted under that first visit's source. Revenue is the
  sum of those customers' deal values. A lead from a later visit can therefore
  count under another source than its customer.
- **History**: raw analytics are kept 13 months; these reports cover no further
  back. Leads were recorded as analytics events only from the launch of funnel
  analytics, so leads and conversion are 0 before that.
- **Tracked link**: a link to a funnel step tagged with `utm_source`,
  `utm_medium`, `utm_campaign` and optionally `utm_content` and `utm_term`
  (`url`), plus a short URL (`shortUrl`) that redirects to it and counts
  **clicks**: every request of the short URL except bots, per UTC day, without
  recognising people. A link's visitors, leads, customers and revenue are those
  of the funnel's visits with the link's source, medium, campaign and content
  (the Sources report), so visits through the tagged URL without the short link
  count too, and links with the same four values show the same numbers
  (`utm_term` doesn't split them).

## Workflow

### 1. Resolve the scope

- Without a named funnel, report on all funnels of the account (omit
  `funnelId`). If the user names one, call `list_funnels` with `query` set to the
  name and pass its `id` as `funnelId`; ask if several match. Never guess ids.
- Period: `from` and `to` as ISO 8601 with offset, both inclusive, and the
  user's IANA `timeZone` (for example `Europe/Copenhagen`). Without them the
  tools cover the last 30 days. State the period in the answer.
- Add `compare: true` when the user asks whether a source grew or shrank; each
  item then carries `previous` for the same number of days before the period.

### 2. Pick the report

| Question | Tool | `groupBy` |
| :-- | :-- | :-- |
| Which channels bring traffic, leads, customers | `get_funnel_analytics_sources` | `Channel` (default) |
| Which websites send visitors | `get_funnel_analytics_sources` | `ReferrerHost` |
| Which platform or medium (facebook, newsletter, cpc) | `get_funnel_analytics_sources` | `UtmSource`, `UtmMedium` |
| Which campaign, ad or keyword | `get_funnel_analytics_sources` | `UtmCampaign`, then `UtmContent` (ad variant) or `UtmTerm` (keyword) |
| Devices, browsers, systems, countries, screen sizes | `get_funnel_analytics_audience` | `DeviceType` (default), `Browser`, `Os`, `CountryCode`, `ScreenSize` |
| One source or campaign over time | `get_funnel_analytics_timeseries` | filter with `channel`, `utmSource` or `utmCampaign` |
| Totals to put a source in context | `get_funnel_analytics_summary` | same filters |
| Results of the tracked (UTM) links | `list_tracked_links` | none (one row per link); `includeArchived: true` adds archived links |

Drill down by combining a grouping with a filter: campaigns within paid social
are `groupBy: "UtmCampaign"` with `channel: "PaidSocial"`; countries of one
campaign are the audience report with `utmCampaign` set. UTM filters are exact
matches, so use the `key` exactly as a previous report returned it.

### 3. Interpret

- Each source item has `key`, `visitors`, `sessions`, `leads`,
  `conversionRate`, `opportunities`, `customers` and `revenue`. Items come
  sorted by visitors (top 100); `other` sums the rest and is absent when empty.
  Audience items have `key`, `visitors`, `leads` and `conversionRate`.
- A `null` key means none: direct visits for `ReferrerHost`, no such parameter
  for the UTM groupings, unknown for the audience. In UTM reports the null row
  is untagged traffic, often the largest; report it as "no campaign", not as a
  campaign.
- Rank by what the user asked: reach by visitors, lead generation by leads,
  efficiency by conversion rate, money by customers and revenue. Don't crown a
  source on a handful of visitors or leads; say when a rate rests on a small
  sample.
- Don't divide customers by leads per source as a close rate: leads are
  counted by visit source and customers by first touch, so they can sit under
  different sources.
- Revenue is only as complete as the deal values on contacts. Customers with no
  revenue mean the values were not entered (the `lead-followup` skill sets
  them).
- The visitors of all sources add up to more than the summary's visitors,
  because one visitor can arrive through several sources in a period.
- Tracked links come newest first, 20 per page (follow `hasNextPage`). Each has
  `name`, `utmSource`, `utmMedium`, `utmCampaign`, `utmContent`, `shortUrl`,
  `archivedAt` and `stats` (`clicks`, `visitors`, `sessions`, `leads`,
  `conversionRate`, `customers`, `revenue` for `stats.from` to `stats.to`).
  Clicks and visitors measure different things: visitors can exceed clicks
  when the tagged URL is used directly, and clicks can exceed visitors when
  people click twice or leave before the page loads.

### 4. Report

Lead with the answer in one or two sentences, then one compact table, largest
first, at most 10 rows with the rest summed as "Other". Example:

> Paid social brought the most leads, but email converts best and brought the
> most revenue (1-30 Sep).
>
> | Channel | Visitors | Leads | Conv. | Customers | Revenue |
> | :-- | --: | --: | --: | --: | --: |
> | Paid social | 2,140 | 96 | 4.5% | 3 | 4,500 |
> | Organic search | 1,310 | 41 | 3.1% | 2 | 3,000 |
> | Email | 420 | 38 | 9.0% | 5 | 9,800 |
> | Direct | 690 | 12 | 1.7% | 0 | 0 |

With `compare: true`, add a change column for the metric the user cares about.
When you show countries, add the line "IP geolocation by DB-IP
(https://db-ip.com)" under the table; Captino's country data requires it.
For tracked links, use the columns Link (`name`), Campaign, Clicks, Visitors,
Leads, Conv., Customers and Revenue, and mark archived links.

End with at most two concrete observations tied to the numbers, for example a
campaign with many visitors and no leads. Offer the `funnel-dropoff` skill (its
step report takes the same `channel` and `utmCampaign` filters) when a source
brings traffic that doesn't convert, and `funnel-performance` for the funnel's
overall trend.

## Create a tracked link

When the user asks for a campaign, ad, newsletter or QR code link:

1. Resolve the funnel with `list_funnels`. The link opens the funnel's first
   published step; for another step, call `list_funnel_steps` and pass the `id`
   of a step with `isPublic: true` as `funnelStepId`.
2. Pick the `preset` from the platform: `FacebookAds` (facebook /
   paid_social), `InstagramAds` (instagram / paid_social), `GoogleAds` (google /
   cpc), `LinkedIn` (linkedin / paid_social), `TikTok` (tiktok / paid_social),
   `Newsletter` (newsletter / email) or `QrCode` (qr-code / offline). A preset
   fills in `utmSource` and `utmMedium`; with `Custom` (the default) both are
   required.
3. `utmCampaign` is required: short, lowercase, words joined by hyphens
   (`spring-webinar`). When the link belongs to an existing campaign, reuse its
   exact value (from `list_tracked_links` or the `UtmCampaign` report) so the
   numbers add up under one campaign. Use `utmContent` for the ad or variant
   (`video-a`) and `utmTerm` for a keyword. Values are stored trimmed and
   lowercased.
4. Propose a `name` (for example "Spring webinar - Facebook video A"), show the
   user the funnel, step, name and UTM values, and create the link only after
   they confirm. Every call creates a new link, so don't repeat it; after an
   error, check `list_tracked_links` before trying again.
5. Call `create_tracked_link` and give the user both addresses: `shortUrl`
   counts clicks and suits QR codes, print, posts and bios; `url` is the tagged
   funnel address itself, for ad platforms that want the landing page's own
   domain. A `null` `url` means the funnel has no published step yet; the link
   works once one is published.
