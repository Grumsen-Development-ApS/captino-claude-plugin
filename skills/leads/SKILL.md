---
name: leads
description: Review Captino leads and contacts - list new or recent leads, search a contact by name, email or phone, see how a lead found the funnel (first touch channel and campaign), its visits, opt-ins, activity and meetings, and pipeline counts per status. Use when the user asks "any new leads", "who signed up this week", "find contact X", "what did this lead do", "where did this lead come from", or "how many leads, opportunities or customers do I have".
---

# Leads

Read-only review of leads and contacts from the Captino MCP server. To change
a lead (status, value, note, meeting) use the `lead-followup` skill.

## Prerequisites

Uses the Captino MCP tools `list_leads`, `list_contacts`, `get_contact`,
`get_contact_activity`, `get_contact_journey`, `list_contact_opt_ins`,
`get_contact_pipeline_stats` and `get_contact_options`. Needs **Contact: read**
access, granted when connecting Captino. If the tools are missing or fail with
401/403, run the `captino-setup` skill.

**Paid plan.** `get_contact_journey` is funnel analytics and needs an active
paid Captino plan; the other tools here work on every plan. If it fails with
"Performance and funnel analytics are part of the paid plans", tell the user
the visit-by-visit journey needs an active paid plan and that they can upgrade
in Captino. Don't retry it and don't piece visits together from other tools;
answer with the contact's first touch, activity and opt-ins and say that the
journey is not available.

## Domain facts

- Pipeline `status` progression: `Contact` (captured from an opt-in) →
  `Lead` (submitted a form or was promoted) → `Opportunity` (deal under
  negotiation) → `Customer` (closed). `Lost` means they left the process.
  So "leads" in the narrow sense is `status = Lead`; "everyone who signed up"
  is all statuses. Ask or state which one you used when it matters.
- `qualityStatus`: `Pending` (not reviewed), `Good`, `NotRelevant`, `Spam`.
- Lists are paged: `page` (1-based) and `itemsPerPage` (max 100). Responses
  include `hasNextPage` and `totalPages`.
- Contacts beyond the subscription limit are hidden. When a response has
  `hiddenContacts > 0`, always tell the user how many are hidden and that
  upgrading the plan reveals them.
- There is no server-side date filter. For "this week" or "since Monday",
  order by `createdAt` descending and stop paging once `createdAt` is older
  than the cutoff.
- `firstTouch` on every contact (from `list_leads`, `list_contacts` and
  `get_contact`) is how the contact first found a funnel: `at`, `channel`
  (`Direct`, `PaidSocial`, `PaidSearch`, `OrganicSocial`, `OrganicSearch`,
  `Email`, `Referral`, `Other`), `referrerHost`, `utmSource`, `utmMedium`,
  `utmCampaign`, `utmContent`, `utmTerm`, `clickIdType` (the ad click id, such
  as `Fbclid` for Meta or `Gclid` for Google Ads) and `landingFunnelStepId`.
  It is null when no tracked visit is linked to the contact.
- Visitors are recognised per calendar month without cookies, so visits from
  other months can be missing and a visit can occasionally belong to someone
  else. Raw visits are kept 13 months.

## Workflow

### New or recent leads

1. Call `list_leads` (or `list_contacts` with `status` if the user means
   another stage) with `itemsPerPage: 50`. `list_leads` is newest first.
   For `list_contacts` pass `orderBy: "createdAt"`, `descending: true`.
2. Filter by the cutoff date locally. Page further only while the last item is
   still inside the period.
3. Present a table: name, email, status, quality, created (date only),
   deal value if non-zero. Group by day if there are more than ~15.
4. If the user wants to know where the leads came from, add a "Source"
   column from each lead's `firstTouch` (channel, plus `utmCampaign` or
   `referrerHost` when set); it is already in the list, no extra calls. For the
   funnel they signed up in, call `list_contact_opt_ins` per lead (one call per
   contact, so at most ~10 leads unless asked) and add a "Funnel" column.
   For totals per channel or campaign rather than per lead, use the
   `traffic-sources` skill.

### Find a contact

1. `list_contacts` with `query` set to the name, email or phone fragment.
2. If exactly one result, call `get_contact` for full details. If several,
   show them and ask which one.

### Where did this lead come from, what did this lead do

1. Resolve the contact as above.
2. `get_contact_journey` returns `firstTouch` with the landing funnel and step
   names, and `sessions` (visits, newest first, at most 100; `hasMoreSessions`
   when there are more). Each visit has its source (`channel`, `referrerHost`,
   UTM parameters, `clickIdType`), `deviceType`, `browser`, `os`,
   `countryCode`, `pageViews`, `engagedSeconds`, the `steps` viewed in order
   with engaged seconds, and its `events` (`OptIn`, `FormSubmit`).
3. `get_contact_activity` returns `funnelActivities` (per funnel: visits,
   opt-ins, form submissions with timestamps), `meetings` and `lastActivity`.
4. `list_contact_opt_ins` returns each form sign-up with `funnelName`,
   `funnelStepId`, `acceptedTerms`, `timeZone`, `createdAt`.
5. Summarise as a short timeline: how they first arrived (channel and
   campaign), visits before signing up, steps viewed and time spent, forms
   submitted, whether they came back after signing up, meetings held or
   scheduled, last activity. Note if `acceptedTerms` is false. For "where did
   this lead come from" alone, `firstTouch` from `get_contact` is enough.

### Pipeline counts

Call `get_contact_pipeline_stats`. It returns `contacts`, `leads`,
`opportunities`, `customers`, `lost` and `totalValue`. Present as one row per
stage. Compute a simple win rate = `customers / (customers + lost)` only when
both are non-zero.

## Reporting

Lead with the answer ("You got 12 new leads this week, 9 from Spring Campaign"),
then the table. Keep personal data to what the user needs; don't dump notes or
phone numbers unless asked. Suggest `lead-followup` when the user's next step is
to qualify or move a lead.
