# Captino plugin for Claude Code

Connects Claude Code to the Captino MCP server at `https://api.captino.io/mcp`
and adds skills for working with funnels, pages and leads.

## Install

This repository is both the plugin and its marketplace:

```shell
/plugin marketplace add Grumsen-Development-ApS/captino-claude-plugin
/plugin install captino@captino
```

Or test a local checkout without installing:

```bash
claude --plugin-dir .
```

## Connect

The server uses OAuth, so there is nothing to configure: Claude Code discovers
the Captino sign-in and registers itself.

1. Run `/mcp`, select `plugin:captino:captino` and choose **Authenticate**.
   (`claude mcp login plugin:captino:captino` does the same from a shell.)
2. Sign in on captino.io and tick the resources Claude Code may use on the
   consent screen. Grant Funnel write, Contact write, Form write, Performance
   read and Subscription read to use every skill.
3. Approve. The server shows as connected in `/mcp`.

The connection acts as the user who approved it, in that user's Captino
account. Tokens are stored by Claude Code and refresh on their own. Connected
apps are listed in Captino under **Settings → MCP** (`/app/mcp-settings`),
where they can be revoked. To change permissions, sign in again: `/mcp` →
**Clear authentication** → **Authenticate**.

## Skills

| Skill | What it does | Needs |
| :-- | :-- | :-- |
| `/captino:funnel-performance` | Visitors, leads, conversion and revenue for a period, change vs previous period, trend, who is on the funnels now, funnel ranking, head-to-head, anomaly alerts | Funnel read, Performance read, paid plan |
| `/captino:funnel-dropoff` | Per-step reach and exit rate, biggest drop, slow pages (Core Web Vitals), per-question form drop-off | Funnel read, Performance read, paid plan |
| `/captino:traffic-sources` | Visitors, leads, customers and revenue per channel, referrer and UTM campaign (first-touch attribution); audience by device, browser, OS, country; tracked (UTM) link results and new tracked links | Funnel read, Performance read, paid plan; Funnel write to create links |
| `/captino:leads` | New leads, contact search, first touch and visit-by-visit journey (paid plan), activity, pipeline counts | Contact read |
| `/captino:lead-followup` | Qualify a lead, move it through the pipeline, set deal value, add a note, schedule a meeting | Contact write |
| `/captino:pipeline-report` | Weekly or monthly account overview: pipeline, traffic and leads, customers and revenue by channel, funnels, subscription usage | Contact, Funnel, Performance, Subscription read; paid plan for the analytics sections |
| `/captino:page-builder` | Build, edit and publish funnel step pages (landing, opt-in, thank-you, popups) from a brief | Funnel write |
| `/captino:form-builder` | Build, edit and publish multi-question forms (lead, qualification, survey) and add them to a funnel as a form step | Form write, Funnel write |
| `/captino:captino-setup` | Connect and sign in, change permissions, troubleshoot 401/403/missing tools | none |

Claude also picks these skills up on its own from natural questions such as
"how did Spring Campaign do last week" or "any new leads today".

## MCP tools

The server exposes only the tools the granted permissions allow. Each group
below is one resource on the consent screen, with the OAuth scopes
`<resource>:read` and `<resource>:write` (`funnel:read`, `contact:write`, ...);
Performance and Subscription are read only. Write implies read.

- **Funnel**: `list_funnels`, `get_funnel`, `list_funnel_steps`, `create_funnel`,
  `update_funnel`, `set_funnel_active`, `create_funnel_step` (site step, or form
  step with `formId`), `set_funnel_step_visibility`, `set_funnel_step_form`,
  `set_form_step_completion`, `delete_funnel`, `create_tracked_link` (paid plan)
- **Page builder** (Funnel permission): `get_page_builder_reference`,
  `get_page_project`, `validate_page_project`, `save_page_project`, `publish_page`
- **Fonts** (Funnel or Form permission): `list_custom_fonts`
- **Contact**: `list_contacts`, `list_leads`, `get_contact`, `get_contact_activity`,
  `get_contact_journey` (paid plan), `list_contact_opt_ins`,
  `get_contact_pipeline_stats`, `get_contact_options`, `list_contact_log`,
  `update_contact`, `add_contact_log`, `set_contact_next_step`,
  `create_contact_meeting`
- **Performance**: `list_funnel_performance` (paid plan),
  `get_funnel_performance`, `compare_funnel_performance_with_previous_period`,
  `get_funnel_step_performance` (paid plan), `get_funnel_conversion_stats`,
  `get_form_step_performance`, `compare_funnels` (paid plan)
- **Funnel analytics** (Performance permission, paid plan):
  `get_funnel_analytics_summary`, `get_funnel_analytics_timeseries`,
  `get_funnel_analytics_sources`, `get_funnel_analytics_steps`,
  `get_funnel_analytics_audience`, `get_funnel_analytics_realtime`,
  `get_form_field_analytics`, `list_tracked_links`, `list_analytics_alerts`
- **Subscription**: `get_subscription`, `get_subscription_usage`
- **Form**: `list_forms`, `get_form`, `create_form`, `update_form`, `publish_form`,
  `delete_form`, `list_form_responses`, `get_form_performance`

Ids are GUIDs, dates are ISO 8601 with offset, lists are paged with `page`
and `itemsPerPage` (max 100). Without an active paid plan the paid-plan tools
return the error "Performance and funnel analytics are part of the paid plans";
the skills report it and stop.

## Development

The tool set is defined in the API repository under `API/MCP/Tools/`. When a
tool is added or renamed there, update the matching skill and the table above,
bump `version` in `.claude-plugin/plugin.json`, and run:

```bash
claude plugin validate .
```
