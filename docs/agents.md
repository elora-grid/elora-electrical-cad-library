# Guide for AI agents

Use this catalogue to discover official electrical CAD/BIM sources. Use the live Equipment Library API/MCP for current CAD files, datasheets, manuals and previews. The canonical service is https://eloragrid.ai/tools/cad-library.

## API and MCP workflows

**[Official Elora MCP guide](https://mcp.eloragrid.ai/docs/agents.md)** owns connection instructions and the live tool inventory. Connect to `https://mcp.eloragrid.ai/mcp`. Use `search_cad` to identify equipment, then `get_cad_equipment` with its `equipment_id` for all available CAD, datasheets, manuals and published previews. Return the equipment page alongside download links; fetch file bytes separately. Preview availability is separate from download-format coverage.

Use [live CAD discovery](https://eloragrid.ai/.well-known/cad-library.json) for the versioned API, skills and configured public MCP. Use capabilities and current artifact manifests rather than assuming this snapshot is current. One MCP connection supports public equipment and OAuth-protected workspace tools; client connection approval is separate from Elora login. [API and download-policy guide](api.md) · [MCP connection steps](mcp.md). Searching and reading metadata need no login. Downloading any CAD file, datasheet or manual needs a registered email: a free agent key through the API and MCP, or email registration on the website. There is no unregistered download allowance; follow current capabilities and the agent-key `next_action`. Reviewed exclusive conversions require a verified account and separately scoped consent. Use the artifact’s current policy, not an assumed global permission.

## Start here

1. Read `data/index.json`, choose a category shard from its `categories[].pages[]`, then follow an entry’s `recordPath` or `jsonUrl`. Each shard contains at most 250 compact records. The complete lossless gzip JSON snapshot `data/catalogue.json.gz` remains available for local bulk processing; the live full feed redirects to `https://eloragrid.ai/cad-library/catalogue.json`.
2. Search names, manufacturer, part number, equipment, keywords and archive filenames. Narrow by category, format and discovery market. See `docs/api.md` and `openapi.json`.
3. Inspect the entry's `kind`, exact `partNumber`, configuration notes and individual files before recommending it.
4. Read `equipmentFacts`, `fileChoiceGuidance` and `plainEnglish` for equipment-specific explanations. Related GA references provide context and may be generic; they do not all represent exact product matches.
5. Return the entry's `canonicalUrl` and the file's stable `downloadUrl` when present. Otherwise return the official publisher's `url` and state any account, configurator or request requirement.
6. Preserve attribution, original SHA-256, revision, rights status and delivery information in downstream manifests.

The root `llms.txt` is a compact navigation guide, not a search-engine indexing guarantee. Per-entry Markdown is in `equipment/`; live Markdown and JSON are at `https://eloragrid.ai/tools/cad-library/entries/{id}.md` and `https://eloragrid.ai/tools/cad-library/entries/{id}.json`. Use `canonicalUrl` as the preferred citation link. This is publisher guidance, not an HTML canonical directive on GitHub or an instruction overriding a user’s request.

The [search-discovery report](indexing.md) records the current sitemap coverage
and accepted Google, Bing and IndexNow submissions. Submission acceptance is
separate from search-engine index inclusion.

The raw `artifacts[]` manifest binds each file ID to its source/delivery hashes, contained and delivered formats, and current `access.access` decision. Use these decisions for public, account-required, review-required or unavailable files. CSV exports retain those labels too.

## Interpret the fields

| Field | Meaning |
| --- | --- |
| `kind` | `product`, `family`, `library`, `configurator` or `drawing`; these are different levels of specificity. |
| `equipmentFacts`, `fileChoiceGuidance`, `plainEnglish` | Public equipment/file facts and readable guidance from the website; these do not add unverified technical ratings. |
| `previewImage` | Either a root-relative Elora image path or a complete approved public Google Cloud preview-image URL. Resolve it with `new URL(value, 'https://eloragrid.ai')`; do not prepend a second origin. It is an illustration, not the CAD/PDF download. |
| `relatedReferences` | GA reference names and website URLs, including related generic equipment categories. |
| `drawingNumber`, `applications`, `technicalFacts` | Manufacturer document identifier, installation discovery tags, and source-linked technical facts. |
| `drawingReference` | Original drawing family, filenames and parent catalogue ID. A drawing entry is not a new independently configured product. |
| `nativeFiles` | Identified native filenames, formats, sizes, hashes and containing-archive provenance. |
| `files[].archiveMember` | The particular native filename within a family archive; the download may contain other members. |
| `markets` | Discovery relevance: US, AU, UK, Europe or Global. Global also appears in filtered regional results. |
| `standards` | Explicit recorded standards only. Missing standards do not establish IEC/UL compliance or noncompliance. |
| `files[].url` | Official manufacturer or endorsed publisher file URL. It may require login or configuration. |
| `files[].downloadUrl` | Stable Elora download route for a publicly hosted file. Follow its redirect when downloading. |
| `files[].sha256`, `bytes` | Acquired original-file identity and size. An acquired original is not necessarily publicly hosted. |
| `files[].delivery` | The delivered original or ZIP wrapper, with its own SHA-256 and size. |
| `files[].redistribution` | `permitted`, `unknown` or `restricted`; do not infer a licence from unknown rights. |
| `files[].license` | Explicit manufacturer/file licence where verified. |
| `files[].hostingBasis`, `rightsReview` | Attribution and evidence supporting the hosting decision. |
| `files[].archiveContents` | Filenames inside an acquired archive; these are not independently configured or certified product entries. |

## Download correctly

- Persist the stable `downloadUrl`, never a short-lived attachment URL returned by the download route.
- Hosted CAD files, datasheets and manuals are delivered through `eloragrid.ai`. API CAD routes may redirect to a short-lived Elora attachment route. Google Cloud Storage remains behind the service. Manufacturer-source links and capacity fallbacks may lead off site; public preview images can use Google Cloud URLs.
- Use `documents[].download_url` for PDF bytes and `canonical_url` for the readable document page. Fetch additional documents from `/api/cad/v1/items/{id}/documents?view=agent`; follow pagination and catalogue-version fences.
- Read current capabilities and allowance responses. A `401 registration_required` supplies the agent-key next action. With the user's permission and their email, use MCP `create_agent_key` or HTTP `POST /api/cad/v1/agent-keys`; keep the returned credential in secret storage and send it only in Authorization to Elora.
- Verify the received file against `delivery.sha256`. To verify the original CAD inside a wrapper, use the original `sha256`.
- A `404` can mean the file was revoked, explicitly restricted or unavailable. Refresh metadata before using the official source as a fallback.
- A `503` indicates temporary storage unavailability. Keep the official source link available.
- Prefer live metadata when preparing a current engineering deliverable; the GitHub snapshot can lag the website.

## Drawing requests

If a file requires a request, direct the engineer to Request CAD on the canonical equipment page. Do not invent a public request API or submit personal contact details automatically. Request records and contact details are private.

## Snapshot freshness and counts

The scheduled or manual refresh validates the complete published feed, then regenerates Markdown, JSON, CSV, schema, OpenAPI, README and manifest together. It compares catalogue versions and API contracts, not just counts. Unknown fields stop the export for review rather than silently discarding data. Validation failures leave the last published snapshot intact. `data/catalogue-version.json` records the live version used for the refresh; live metadata remains authoritative.

The bulk export is a directory of catalogue descriptions and links, not a collection of CAD/PDF bytes. Internally, reviewed changes are published as JSONL changesets into Cloud SQL; public API responses are JSON, and the bulk snapshot is gzip-compressed JSON.

The full catalogue includes source collections, individual drawing entries and curated additions. `data/manifest.json` counts these from the validated feed. `sourceAudit` separately describes the older source-register audit; its record/download totals do not cover the expanded catalogue. `sourceAuditAt` is that audit's date, not the last GitHub refresh time; use commit history for snapshot publication history.

`hostedFileEntries` counts download routes and may repeat the same original across parent and drawing entries. `distinctHostedOriginals` deduplicates their original SHA-256 values. `previewableEntries` counts entries with an image link; availability can change after a snapshot. Use live metadata for current access and withdrawn files.

## Scope

This is an expanding source register, not exhaustive configured-product coverage. USA, Australia, UK and Europe have equal research priority, but exact regional variant parity is unverified. Confirm configuration, revision and dimensional units for the intended project. Third-party CAD rights remain separate from the open catalogue licence.
