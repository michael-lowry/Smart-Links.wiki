# Existing Applications with Smart Link–like Capabilities

This document lists well-known products that already implement behaviors similar to **Smart Links Level 0** (and often beyond):
- They generate links with meaningful, human-readable text (IDs or titles).
- They provide copy/paste or auto-linking behavior that produces readable anchors instead of raw URLs.
- Many also support richer “card” or preview behavior on hover/paste.

The goal is to show that Smart Links are not a novel concept but a generalized pattern that already exists across the industry.
* * *
## Azure DevOps (Azure Boards work items)

**Feature:** Copy work items as HTML / “Copy to clipboard”

Azure DevOps supports copying one or more work items (e.g., User Story, Task) so they can be pasted into email, documents, or other tools. When you use “Copy as HTML” or “Copy to clipboard” in Azure Boards, the clipboard contains:
- A **plain-text** representation (e.g. `Task 2663624: Switch UC4_P_PROD alias to load balancer`)
- An **HTML table** with each work item’s ID and title linked to its URL

This is essentially a Level 0 Smart Link: a short, meaningful anchor (work item type + ID) plus optional context (title), with an underlying URL.

Reference:  
- [Copy or clone work items — Azure Boards documentation](https://learn.microsoft.com/en-us/azure/devops/boards/backlogs/copy-clone-work-items) — Azure Boards documentation

* * *
## Atlassian (Jira, Confluence, Trello) – Smart Links

**Feature:** Smart Links

Atlassian products provide **Smart Links**, where pasting a URL into Jira, Confluence, or other Atlassian editors turns it into a rich link with multiple view modes (inline, card, embed). Atlassian describes this as transforming “ordinary URLs into rich, interactive elements” and notes that “every link is a Smart Link” across supported surfaces.

At minimum, Smart Links provide:
- A **readable label** (page title, issue key like `PROJ-123`, etc.)
- A direct link to the underlying resource

This aligns with Level 0 and adds higher-level capabilities your proposal covers at Levels 1–2.

References:  
- [Collaborate using Smart Links](https://support.atlassian.com/platform-experiences/docs/collaborate-using-smart-links/) — Atlassian Support
- [Use Smart Links to collaborate across products](https://support.atlassian.com/platform-experiences/docs/use-smart-links-to-collaborate-across-products/) — Atlassian Support
- [Produce reports and integrate with other apps using Smart Links](https://support.atlassian.com/platform-experiences/docs/produce-reports-and-integrate-with-other-apps-using-smart-links/) — Atlassian Support
* * *
## GitHub – Autolinks and autolinked references

**Feature:** Autolinked references and custom autolinks

GitHub automatically turns certain patterns (issue numbers, PR numbers, commit SHAs, and configured external IDs) into links. For example, referencing `#123`, `GH-123`, or a configured pattern will render as a short link that points to the full URL.

Key points:
- The **anchor text** is compact (e.g. `#123` or `ABC-42`), not the full URL.
- Admins can configure **autolinks** for external systems (like Jira or Zendesk) so an ID becomes a link to an external URL.

This exactly matches the Level 0 idea of “short, readable identifier → full URL”.

References:  
- [Autolinked references and URLs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls) — GitHub Docs
- [Save time linking resources with autolink references](https://github.blog/news-insights/product-news/introducing-autolink-references/) — GitHub Blog
* * *
## Slack – Link unfurling

**Feature:** Link unfurling

When a user pastes a URL in Slack, Slack fetches the page and attaches a **preview** with title, description, and sometimes image. Slack also supports app-specific unfurling via its API, where an app can return a rich card for certain domains.

While Slack typically displays the raw URL in the message body, the **preview card** behaves like a rich Smart Link:
- Preview shows a title (resource name) and other fields.
- Cards are clickable to open the underlying URL.

This is a Level 0 link (clickable URL) plus Level 2–style preview.

Reference:  
- [Unfurling links in messages](https://docs.slack.dev/messaging/unfurling-links-in-messages/) — Slack Developer Docs
* * *
## Microsoft Teams – Link unfurling

**Feature:** Link unfurling in Teams messages

Microsoft Teams lets apps register for specific domains so that when a user pastes a URL, Teams sends the URL to the app, and the app responds with an Adaptive Card preview.

Highlights:
- The message retains a clickable URL (Level 0).
- The app can render a rich, structured card with title, status, and actions (similar to your Level 2 preview).

References:  
- [Add link unfurling to your app manifest](https://learn.microsoft.com/en-us/microsoftteams/platform/messaging-extensions/how-to/link-unfurling) — Microsoft Teams documentation
- [Link unfurling with Teams AI Library](https://learn.microsoft.com/en-us/microsoftteams/platform/teams-ai-library/in-depth-guides/message-extensions/link-unfurling) — Microsoft Learn
* * *
## Notion – Link previews and mentions

**Feature:** Link previews and “mention” links

Notion supports link previews where a pasted URL from supported platforms (Jira, GitHub, Slack, Trello, etc.) becomes a live, synced preview inside a page. It also supports “mentions,” where pasting a link can create a more compact visualization (chip-style) rather than a full preview.

Characteristics:
- A **condensed link representation** (mention chip) with readable text.
- Optional expanded card with more detail.

Again, Level 0 (clickable, labeled link) plus richer behaviors.

References:  
- [Link previews — Notion Help Center](https://www.notion.com/help/link-previews) — Notion Help Center
- [Bring live links into your Notion workspace with link previews](https://www.notion.com/help/guides/notion-api-link-previews-feature) — Notion Guide
- [Use link previews to collaborate, manage projects, and ship faster](https://www.notion.com/help/guides/manage-projects-using-link-previews) — Notion Guide
* * *
## Google Docs – Smart Chips

**Feature:** Smart chips for links

Google Docs supports **smart chips** for people, files, calendar events, and also for third-party services. When a URL is pasted, it can be converted into a chip showing the resource name; hovering or clicking reveals more information.

For third-party services, the behavior is powered by add-ons that detect known links and present rich previews. This maps closely to:
- Level 0: link with readable label (the chip text).
- Level 2: structured preview on hover/click, supplied by an API.

References:  
- [Create smart chips for link previewing in Google Docs](https://developers.googleblog.com/create-smart-chips-for-link-previewing-in-google-docs/) — Google Developers Blog
- [Preview links with smart chips](https://developers.google.com/workspace/add-ons/guides/preview-links-smart-chips) — Google Workspace Developers
* * *
## ServiceNow – Copy Link and link unfurling in integrations

**Feature:** Record “Copy Link” and unfurling in Teams integration

ServiceNow provides a “Copy Link” action for records, which copies a URL that can be pasted into other tools (e.g. email, chat). Documentation and community articles describe how the “Copy Link” action generates URLs and how to configure its behavior (e.g. where it lands in the portal).

Additionally, ServiceNow for Microsoft Teams supports link unfurling so that supported ServiceNow links pasted into Teams generate content-rich previews.

Together, these features give:
- Level 0: direct record URLs that can be copied and pasted.
- Beyond Level 0: rich previews when those links are pasted into Teams.
    
References:  
- [Change the Copy Link action in Knowledge articles when viewed from Agent WorkSpace](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0868501) — ServiceNow Knowledge Base
- [Unfurl web links in Microsoft Teams chat](https://www.servicenow.com/docs/bundle/zurich-employee-service-management/page/product/sn-teams/concept/enable-link-unfurling-it.html) — ServiceNow Documentation