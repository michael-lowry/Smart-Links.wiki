![Smart Links Logo](https://michael-lowry.github.io/Smart-Links/smart_links_logo.svg)

[**Smart Links**](https://michael-lowry.github.io/Smart-Links/smart_links_demo.html)

v0.1 (Draft)

# 1\. Overview

This document defines Structured Link Metadata (SLM) v0.1, an application profile for enhancing ordinary hyperlinks with human-friendly text and optional structured metadata, while remaining fully backward-compatible with plain text and HTML. Informally, SLM describes what we refer to as Smart Links.

Smart Links are a simple, backwards-compatible way to represent references to resources (e.g., work items, incidents, documents) that:
* Look good and are readable in plain text and HTML.
* Are accessible (good anchor text, screen-reader-friendly).
* Can be upgraded to rich previews, chips, or cards without breaking basic links.
* Build on existing, widely adopted standards (HTML, Markdown, Open Graph, oEmbed-style JSON).

SLM defines four incremental levels of support:
* **Level 0 — Semantic anchors**

    Links use nouns or noun phrases as anchor text, clearly naming the target resource, with optional context text outside the link. This level can be adopted purely as a writing and design convention.

* **Level 1 — Copy-aware links**

    Builds on Level 0. A “Copy Smart Link” action produces useful representations of the link in plain text and HTML, so links can be pasted consistently into email, chat, and documentation.

* **Level 2 — Embedded capsules**

    Builds on Level 1. The HTML version of a link includes an embedded metadata capsule (for example, a small JSON blob) describing the target resource. Compatible clients can render richer chips/cards without any network calls; other clients simply render the anchor and context text.

* **Level 3 — Federated previews**

    Builds on Level 2. The origin system exposes a simple JSON preview endpoint (for example, `/.well-known/smartlink`), allowing clients to request fresh resource metadata for hovercards and dynamic previews in a federated, origin-first way.

Implementers can stop at Level 0 and still be “SLM conformant.”

* * *

# 2\. Goals

-   **Simple to adopt**: A team can reach Level 0 in one sprint.
-   **Backward compatible**: All Smart Links are valid, normal links in plain text and HTML.
-   **Incremental**: Each level adds capabilities without breaking previous levels.
-   **Standards-friendly**: Reuse existing patterns (Open Graph, oEmbed-style JSON) rather than inventing new ones.
-   **Accessible by default**: Good anchor text and link semantics are part of the spec.

* * *

# 3\. Non-goals

Smart Links v0.1 does **not** define:

-   A visual design (chips vs badges vs cards) — that’s up to the product/UI layer.
-   A single global redirector or central aggregator.
-   Any particular auth. mechanism (OIDC, SAML, etc. are out of scope).

* * *

# 4\. Terminology

-   **Resource**: The thing being linked (e.g., “Task 2676014”, “INC12345678”, “Q3 Release Notes”).
-   **Anchor text**: The visible text inside the <a> tag.
-   **Context text**: Optional plain text around the anchor, e.g., : Create pipeline….
-   **Smart Link capsule**: A small JSON blob attached to a link that describes the resource.
-   **Origin**: The application that owns the resource and serves its URL.

* * *

# 5\. SLM Level 0 — Semantic anchors

Level 0 defines the **anchor text rules** and **optional context text** for SLM. It requires no changes to copy behavior, no network calls, and no new endpoints. This level can be adopted purely as a writing and design convention.

## 5.1 Anchor text rules (required for Level 0)

1.  Anchors _must_ be nouns or noun phrases that clearly name the target resource.  
    Example:  
    `Task 2676014 — Create pipeline to fetch Helm chart`  
2.  Anchors _must not_ be:
    - “click here”, “here”, “this”, “more”
    - Bare URLs (for example: [https://example.com/…](https://example.com/%E2%80%A6))        
3.  Anchors _should_ be meaningful out of context, for example when read in a screen-reader “list of links”.
4.  Anchors _should_ be reasonably concise (aim for ≤ ~70 characters), with longer detail moved into surrounding context text.
    
Recommended patterns:

- Numbered resource:  
    `{TYPE} {NUMBER} — {Short title}`
    
    Examples:  
    Task 2676014 — Create pipeline to fetch Helm chart  
    INC12345678 — DB failover error
    
- Unnumbered resource:  
    `{Short title}`
    
    Example:  
    Q3 2026 Release Notes
    

## 5.2 Context text (optional but recommended)

Context text _may_ appear outside the anchor to add detail, keeping the anchor itself short and focused on naming the resource.

Example:
```
Task 2676014: Create pipeline to fetch Helm chart and add it to git
^ anchor      ^ context
            ^ separator
```
    
In HTML, that becomes:
    `<a href="https://example.com/workitems/2676014">Task 2676014</a>: Create pipeline to fetch Helm chart and add it to git`
    
Any implementation that follows these anchor and context rules is **SLM Level 0 conformant**.

## 5.3 Separators (optional)
SLM does **not** prescribe a single separator format. Existing applications already use a variety of separators between:
* Record type and record number (for numbered resources), and
* The anchor and any following context text.

To avoid invalidating existing patterns, SLM treats separators as **optional** and leaves their exact form to implementers. When separators are used, they should fulfill two primary goals:
1. **Readability** — the resulting text should be easy to scan and understand.
2. **Consistency** — a given system should be internally consistent in its separator usage.

### 5.3.1 Separators within anchors (record type and number)
For numbered resources, a separator _may_ appear between the record type and the record number as part of the anchor. All of the following are acceptable SLM Level 0 anchors (assuming they name the same incident):
* INC12345678
* INC-12345678
* INC_12345678

Implementers _may_ choose spaces, hyphens, underscores, or other simple separators here. The key requirement is that the overall anchor remains a **clear noun or noun phrase** naming the resource (for example, “INC12345678 — DB error message”).

### 5.3.2 Separators between anchor and context text
For all resources (numbered or unnumbered), a separator _may_ appear between the anchor and any following context text. Typical separators include a colon, dash, em dash, or double hyphen.
All of the following formats are acceptable SLM Level 0 anchors plus context:
* INC12345678 DB error message
* INC-12345678: DB error message
* INC_12345678 — DB error message
* Task 12345678: Create pipeline to fetch helm chart
* Task 12345678 -- Create pipeline to fetch helm chart

In these examples:
* The **anchor** is the noun/noun phrase naming the resource (for example, `INC-12345678`, `Task 12345678`).
* The **separator** and the following text are part of the surrounding **context**, not required by the spec but recommended when they improve readability.

Implementers _should_:
* Choose one or a small set of separators per system and use them consistently.
* Prefer separators that are visually clear and work well in plain text and HTML (for example `:`, `—`, `-`, `--`, or a single space).

As long as the anchor itself remains a noun or noun phrase naming the target resource, SLM Level 0 does not constrain the specific separators used.

* * *

# 6\. SLM Level 1 — Copy-aware links

Level 1 adds a standard **“Copy Smart Link”** behavior so links can be pasted consistently into email, chat, and documentation.
Level 1 still requires no network calls or new endpoints.

## 6.1 Copy formats (required for Level 1)

A **“Copy Smart Link”** action _should_ place multiple representations on the clipboard so that pasting is destination-aware. The required formats are `text/plain` and `text/html`. These are the two text data types mandated by the W3C draft standard [Clipboard API and events](https://www.w3.org/TR/clipboard-apis/).

### 6.1.1 Plain text (`text/plain`)
The `text/plain` clipboard payload _must_ include:
* The anchor text/resource identifier
* The context text, if defined
* the URL in literal form

Implementations _may_ choose one of the following plain-text encodings, or another encoding that meets the above requirements. Implementations _should_ apply the chosen encoding consistently within a given system.

- **Example A: Plain text encoding**

    `Task 2676014: Create pipeline to fetch Helm chart and add it to git -- https://example.com/workitems/2676014`

- **Example B: Markdown encoding**

    `[Task 2676014]([https://example.com/workitems/2676014](https://example.com/workitems/2676014)): Create pipeline to fetch Helm chart and add it to git`

### 6.1.2 HTML (`text/html`)
The `text/html` clipboard payload _should_ be included if the client supports multi-format clipboard writes.
`<a href="[https://example.com/workitems/2676014](https://example.com/workitems/2676014)"> Task 2676014 </a>: Create pipeline to fetch Helm chart and add it to git`

Consumers that understand HTML will use that format; others fall back to the **plain-text** representation. If Markdown-encoded text is included in the plain text representation, consumers _may_ decode this text and display a clickable link.

In the **Plain text** example:
* `Task 2676014` is the anchor (noun phrase naming the resource).
* `:` is a separator between the anchor text and context text.
* `Create pipeline to fetch Helm chart and add it to git` is context text.
* `--` is a separator between the context text and the URL.

The `--` separator is just an example. Implementers _may_ choose a different separator (for example, `:`, `—`, or another clear delimiter), in line with the “**Separators (optional)**” guidance in Level 0 above. The goals remain:
1. Readability of the combined text.
2. Consistency within a given system.

Any implementation that:
- is Level 0 conformant, and
- implements the multi-flavor “Copy Smart Link” behavior as described above,

is **SLM Level 1 conformant**.

* * *

# 7\. Smart Links Level 2 — Structured (capsule, no network required)

Level 2 adds an **embedded metadata capsule** to HTML links. This capsule allows clients (chat, docs, editors) to render richer chips/cards **without any network calls**.

## 7.1. Capsule attribute
When copying as HTML, the link _may_ include a data-smartlink attribute containing a small JSON document:
```
<a href="https://example.com/workitems/2676014"
   data-smartlink='{
     "version": "0.1",
     "system": "devops",
     "type": "task",
     "key": "Task 2676014",
     "id": "2676014",
     "title": "Create pipeline to fetch Helm chart and add it to git",
     "status": "Active",
     "url": "https://example.com/workitems/2676014",
     "updated_at": "2025-11-30T22:10:00Z"
     "icon_ref": "url:https://example.com/icons/workitem.svg"
   }'>
  Task 2676014
</a>: Create pipeline to fetch Helm chart and add it to git
```

## 7.2. Capsule schema (v0.1)
All fields are optional except `type` and one of (`key`, `id`, `url`). Consumers must ignore unknown fields.
-  `key` (string, optional): Human-readable identifier, e.g. "2676014", "INC12345678".
-  `title` (string, optional): Human-readable title or name.
-  `url` (string, optional): Canonical URL to the resource (should match href).
-  `system` (string, optional): Origin system identifier (recommended when links from multiple systems may be mixed).
-  `type` (string): Resource type, e.g. "task", "incident", "document".
-  `id` (string, optional): Immutable ID, if different (e.g. a GUID or sys\_id).
-  `status` (string, optional): Status in plain language, e.g. "Active", "Closed".
-  `icon_ref` (string, optional): Icon reference token (see Section 10).
-  `version` (string): Smart Link capsule version, e.g. "0.1".
-  `updated_at` (string, ISO-8601, optional): Last updated timestamp.
Additional fields may be included by implementations.

## 7.3. Consumer behavior
Clients that understand Smart Links _may_:
1. Parse data-smartlink JSON.
2. Render a compact chip/card using fields like `type`, `key`, `title`, `status`.
3. Fall back to the <a> tag’s visible text and href if:
    - The attribute is absent.
    - JSON parsing fails.
    - Fields are missing.

Clients _must not_ break basic link behavior; they _must_ still respect the href.

* * *

# 8\. Smart Links Level 3 — Federated previews

Level 3 defines a simple way to fetch **fresh** metadata about a resource, building on oEmbed-style patterns. This is useful for hovercards, dynamic statuses, and cross-app previews.

## 8.1. Preview endpoint (recommended)

An origin _may_ expose a preview endpoint, for example:
`GET /.well-known/smartlink?url=<encoded-url>`
Or:
`GET /.well-known/smartlink?id=<id>&type=<type>`

**Why `/.well-known/smartlink?`**

The /.well-known/ prefix is **not arbitrary**; it comes from \[RFC 5785\], “Defining Well-Known URIs”. That RFC reserves a top-level path `/.well-known/` on HTTP(S) origins for **discovery endpoints** that are shared across different products and services (for example, `/.well-known/openid-configuration` for OpenID Connect, or `/.well-known/security.txt` for security contact info).

By placing the Smart Link preview endpoint at:
`/.well-known/smartlink`
we’re signalling that this is:
- A **standardized, discoverable** entry point for Smart Link metadata on a given origin.
- Intended for **cross-application use**, not just a one-off app-specific API.

This also makes Smart Links easier to promote beyond our own environment: if other organizations or vendors adopt the same pattern, clients can look for Smart Link metadata in a consistent location on any domain, just like they do today for OpenID Connect or other well-known protocols.

At the same time, deployments are free to expose an **equivalent app-specific endpoint** (for example, `/api/smartlink/preview`) and either proxy or alias it to `/.well-known/smartlink` internally—so we get the benefits of a clean, standard-ish URI without constraining individual teams’ internal API layouts.

**8.2. Response format (oEmbed-style JSON)**

The endpoint _should_ return JSON with:
```
{
  "version": "0.1",
  "type": "rich",
  "resource_type": "task",
  "key": "2676014",
  "id": "0a1b2c3d4e5f67890123456789abcdef",
  "title": "Task 2676014 — Create pipeline to fetch Helm chart and add it to git",
  "status": "Active",
  "url": "[https://example.com/workitems/2676014](https://example.com/workitems/2676014)",
  "thumbnail_url": "[https://example.com/workitems/2676014/thumb.png](https://example.com/workitems/2676014/thumb.png)",
  "updated_at": "2025-11-30T22:10:00Z"
}
```

Required:
- `version` (string)
- `type` (string) — _should_ be "rich" for Smart Links
- `resource_type` (string)
- One of (`key`, `id`, `url`)

Other fields are optional and _may_ be ignored by clients.

## 8.3. Client resolution order (example)

A Smart Link-aware client _may_:
1. Use **Level 2 capsule** if present.
2. If fresh data is needed, call the origin’s `/.well-known/smartlink`.
3. If that fails, fall back to:
    - Open Graph tags, if it fetches the page.
    - The anchor text + href only.

## 8.4. Open Graph as a generic fallback (optional)

For generic unfurlers (chat, social tools), the origin _may_ also include Open Graph tags:
```
<meta property="og:title" content="Task 2676014 — Create pipeline to fetch Helm chart and add it to git">
<meta property="og:url" content="[https://example.com/workitems/2676014](https://example.com/workitems/2676014)">
<meta property="og:type" content="article">
<meta property="og:description" content="Work item in project Foo">
```

This is not required for Smart Links conformance, but strongly recommended as a compatibility feature.

* * *

# 9\. Semantics & IDs (semantic vs. opaque)

Smart Links v0.1 is neutral on URL shape, but recommends:
- **Preferred**: Semantic URLs when feasible  
    Example: [https://example.com/tasks/2676014-create-pipeline-to-fetch-helm-chart](https://example.com/tasks/2676014-create-pipeline-to-fetch-helm-chart)
- **Always accepted**: Opaque IDs (e.g., GUIDs, sys_id)  
    Example: [https://example.com/tasks/0a1b2c3d4e5f67890123456789abcdef](https://example.com/tasks/0a1b2c3d4e5f67890123456789abcdef)

Capsules and preview endpoints _should_ provide **both**:
- A human-readable key (like 2676014 or INC12345678).
- A stable id (if different) for durability.

* * *

# 10\. Icon semantics and fetching (optional)

## 10.1. Goals

Smart Link icons are optional, purely cosmetic decorations. The Smart Links spec defines how icon metadata is described and discovered, but does not mandate where icons are hosted or that they exist at all.

- Smart Links _must_ remain fully usable (readable anchor + working link) if icons cannot be loaded.
- Icons _must not_ block link rendering or interaction.
- The same `resource_type` name _may_ mean different things in different systems; icons must therefore be namespaced by system.
- Implementations _may_ host icons per system, in a shared catalog, or bundle them directly in clients.

## 10.2. ## Namespacing: `system` + `type` → icon identity (alternative to explicit icon\_ref)

To avoid collisions (e.g. “service” in different systems), Smart Links that want icons must carry enough information to uniquely identify the icon. Icons are optional and purely cosmetic.

-   `system` (string): A stable identifier for the origin system  
    Examples: “itsm”, “dbportal”, “netsec”, “ado”
-   `type` (string): Type name inside that system  
    Examples: “incident”, “database”, “service”, “task”
    
If `icon_ref` is omitted but `system` and `type` are present, clients may derive a stable icon identity from them. A recommended derivation is:
-   Derived icon reference: `icon_ref = "key:" + system + ":" + type`  
    Examples: `key:itsm:incident`, `key:dbportal:database`, `key:netsec:service`

Rule: Consumers must treat `system` + `type` (or an explicit `icon_ref`) as the basis for icon choice. The `type` alone is not guaranteed to be unique.

**Hierarchical system identifiers**
The `system` identifier may be hierarchical, using dot-separated segments to distinguish families or instances of systems. For example:

-   `itsm` – generic ITSM platform
-   `itsm.servicenow` – ITSM on ServiceNow
-   `itsm.servicenow.esm` – the ESM instance on ServiceNow

Clients must treat `system` as an opaque identifier (i.e., not parse or interpret its internal structure) except for string equality. Any hierarchical semantics are for administrators and documentation, not for protocol behavior.

## 10.3. Icon fields in Smart Link data

Icon metadata is carried using optional fields in both Level 2 capsules and Level 3 preview responses.

### 10.3.1. Level 2 capsule (data-smartlink)

A Smart Link capsule may include:
-   `system` (string) – origin system identifier.
-   `type` (string) – resource type.
-   `icon_ref` (string, optional) – icon reference token.

`icon_ref` is a flexible token. Recommended schemes include:
-   `key:<system>:<type>` (client/local mapping key)  
    Example: `key:itsm:incident`
-   `url:<https://…>` (fetchable icon asset, e.g. SVG/PNG/WebP)  
    Example: `url:https://itsm.example.com/assets/icons/incident.svg`
-   `font:<family>#<glyph>` (best-effort hint, only meaningful where the font is available)  
    Example: `font:bowtie#work-item-bug`

Clients must treat `icon_ref` as an optional hint: failure to resolve or load an icon must not block rendering or interaction.

Example capsule (in data-smartlink):
```
{
"version": "0.1",
"system": "itsm",
"type": "incident",
"key": "INC123456",
"id": "0a1b2c3d4e5f6789",
"title": "Database outage in region A",
"status": "Open",
"url": "https://itsm.example.com/incident/INC123456",
"updated_at": "2025-11-30T22:10:00Z",
"icon_ref": "key:itsm:incident"
}
```

If icon_ref is omitted but system and type are present, clients may derive icon_ref as key:<system>:<type>.

### 10.3.2. Level 3 preview response (`/.well-known/smartlink`)

The preview endpoint _may_ return the same fields:
```
{
"version": "0.1",
"system": "dbportal",
"type": "database",
"key": "db-00042",
"id": "9f8e7d6c5b4a3210",
"title": "db-00042 — Customer reporting database",
"status": "Provisioned",
"url": "https://dbportal.example.com/databases/db-00042",
"icon_ref": "url:https://icons.example.net/smartlink/dbportal/database.svg",
"updated_at": "2025-11-30T22:10:00Z"
}
```

All icon fields are optional; clients _must_ ignore unknown fields.

## 10.4. Client icon resolution order
Clients that wish to show icons SHOULD follow this best-effort resolution order. Icons are optional and purely cosmetic; icon resolution MUST NOT block link rendering or activation.

1.  **Local/client mapping (preferred)**
    -   Use a local map from a stable icon identity to a built-in icon (design-system assets), for example:
        -   `key:itsm:incident` → local “incident” icon
        -   `key:dbportal:database` → local “database” icon
    -   This requires no network access and allows theming (light/dark/high-contrast).
    **Stable icon identity sources (in priority order):**
    -   If `icon_ref` is present and uses the `key:` scheme, clients SHOULD use it directly.  
        Example: `icon_ref = "key:itsm:incident"`
    -   Otherwise, if `system` and `type` are present, clients MAY derive a stable key as:  
        `icon_ref = "key:" + system + ":" + type`  
        Example: `key:itsm:incident`
2.  **Fetchable icon reference (optional)**
    -   If no local mapping exists and `icon_ref` is a fetchable URL reference (e.g., `url:https://…`), the client MAY fetch the icon from that URL (origin-hosted, shared catalog, or CDN).
    -   Fetching MUST be best-effort and MUST NOT block rendering. If the fetch is slow or fails, fall back to a generic icon or no icon.
3.  **Non-portable hints (best-effort)**
    -   If `icon_ref` uses a non-portable scheme (e.g., `font:`), clients MAY render it only when required assets are known to be available in that environment; otherwise they SHOULD ignore it.
4.  **Generic fallback**
    -   If no icon can be resolved, the client MAY use a generic icon based on `type` (e.g., generic “ticket”, “database”) or a generic “link” icon.

**Requirement:** Icon lookup MUST NOT prevent the link from being displayed or activated. Links MUST always render with visible anchor text and a working `href` regardless of icon availability.

## 10.5. Icon source flexibility
The Smart Links v0.1 spec is neutral about where icons are hosted and how they are packaged:
-   Icons MAY be bundled directly into clients (design-system assets).
-   Icons MAY be served by each origin system (for example: `[https://app.example.com/icons/{type}.svg](https://app.example.com/icons/{type}.svg)`).
-   Icons MAY be served by a central icon catalog (for example: `[https://icons.example.net/smartlink/{system}/{type}.svg](https://icons.example.net/smartlink/{system}/{type}.svg)`).
    
Implementations are free to mix these approaches. For example:
-   A client might have local icons for common `system:type` combinations and only fetch icons for rare or custom types.
-   Some systems might not provide icons at all; clients would then rely solely on local mappings and generic fallbacks.

This spec standardizes only how icon metadata is described (`system`, `type`, `icon_ref`) and how clients should gracefully fall back. It does not introduce any new mandatory infrastructure or single point of failure for icons. (This replaces earlier wording that listed `icon_key` and `icon_url`.)

## 10.6. Icon Examples

### 10.6.1. ITSM incident (origin-hosted icon)

Example HTML:
```
<a href="[https://itsm.example.com/incident/INC123456](https://itsm.example.com/incident/INC123456)"
   data-smartlink='{
     "version": "0.1",
     "system": "itsm",
     "type": "incident",
     "key": "INC123456",
     "title": "Database outage in region A",
     "status": "Open",
     "url": "[https://itsm.example.com/incident/INC123456](https://itsm.example.com/incident/INC123456)",
     "icon_ref": "url:https://itsm.example.com/assets/icons/incident.svg"
   }'>
  INC123456
</a>: Database outage in region A
```
-   Clients MAY fetch the icon referenced by `icon_ref` when it uses the `url:` scheme.
-   If the fetch fails, clients fall back to a local icon or generic icon.

### 10.6.2. Database portal entry (central icon catalog)

Example HTML:
```
<a href="[https://dbportal.example.com/databases/db-00042](https://dbportal.example.com/databases/db-00042)"
   data-smartlink='{
     "version": "0.1",
     "system": "dbportal",
     "type": "database",
     "key": "db-00042",
     "title": "db-00042 — Customer reporting database",
     "status": "Provisioned",
     "url": "[https://dbportal.example.com/databases/db-00042](https://dbportal.example.com/databases/db-00042)",
     "icon_ref": "url:https://icons.example.net/smartlink/dbportal/database.svg"
   }'>
  db-00042
</a>: Customer reporting database
```
Clients MAY ignore the `url:` reference and use a local icon for `key:dbportal:database` if one exists (derived from `system` + `type`).

* * *

# 11\. Accessibility considerations

Implementations _should_:
- Follow the **anchor text rules** (Section 5.1) to ensure link purpose is clear.
- Avoid anchors like “click here” or raw URLs.
- Ensure links are keyboard-focusable and have a visible focus indicator.
- Use ARIA attributes (aria-label, aria-labelledby) only to improve or provide the accessible name, not to hide important visible text.

* * *

# 12\. Versioning & extensibility
- The `version` field in capsules and preview endpoints refers to the **Smart Link spec version**, not the resource version.
- Implementations _must_ ignore unknown fields in JSON capsules and preview responses.
- Future versions _may_:
    - Add fields.
    - Define additional endpoints or auth patterns.
    - Add more levels (e.g., analytics, annotations).

* * *

# 13\. Conformance summary

An implementation is:

- **SLM Level 0 conformant** if:  
    – It follows the anchor text and context rules for semantic anchors (links as nouns/noun phrases referring to objects).
- **SLM Level 1 conformant** if:  
    – It is Level 0 conformant; and  
    – Its “Copy Smart Link” behavior always copies a plain text and HTML representation representation of the link.
- **SLM Level 2 conformant** if:  
    – It is Level 1 conformant; and  
    – It includes an embedded metadata capsule (for example, a data-smartlink JSON blob) in the HTML for links, describing the target resource.
- **SLM Level 3 conformant** if:  
    – It is Level 2 conformant; and  
    – It exposes an origin-hosted preview endpoint (for example, /.well-known/smartlink) that returns valid JSON describing the resource for use in previews and hovercards.