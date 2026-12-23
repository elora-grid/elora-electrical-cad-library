# CAD library APIs

The canonical service is https://eloragrid.ai/tools/cad-library. Metadata reads are public. The versioned API and public MCP are live. Check discovery and capabilities for current endpoints, catalogue identity and limits; the catalogue endpoints below remain available.

## Versioned agent API

For MCP, use the [official connection guide linked here](mcp.md). The running server owns the current tool inventory and setup instructions. The Python and TypeScript clients below use the HTTP API directly and do not require an MCP connection.

Start at [CAD discovery](https://eloragrid.ai/.well-known/cad-library.json). It links the [v1 OpenAPI contract](https://eloragrid.ai/api/cad/v1/openapi.json), [current capabilities](https://eloragrid.ai/api/cad/v1/capabilities), [workflow guide](https://eloragrid.ai/tools/cad-library/agents.md), [skills catalogue](https://eloragrid.ai/.well-known/skills/index.json) and configured MCP endpoint. See [MCP setup](mcp.md).

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/cad/v1/capabilities` | Actual published item count, formats, version and limits. |
| GET | `/api/cad/v1/items` | Search by `q`, `manufacturer`, `part_number`, `category`, `format`, `page`, `limit` and `catalogue_version`. |
| GET | `/api/cad/v1/items/{id}` | Exact item and its first artifact manifests. |
| GET | `/api/cad/v1/items/{id}/related` | Evidence-labelled relationships; similar or family items do not establish compatibility. |
| GET | `/api/cad/v1/items/{id}/artifacts` | Paginated prepared files and their individual access policies. |
| GET | `/api/cad/v1/items/{id}/documents?view=agent` | Paginated datasheets and manuals, with sources and download links. |
| GET | `/api/cad/v1/documents/{id}/download` | Deliver an admitted document PDF through Elora. |
| GET | `/api/cad/v1/allowance` | Current caller allowance and recovery actions. |
| POST | `/api/cad/v1/agent-keys` | With user permission and their email, create a scoped free download credential. |
| POST | `/api/cad/v1/deliveries` | Plan independent download links for 1–50 distinct `artifact_ids`. |
| GET | `/api/cad/v1/artifacts/{artifact_id}/download` | Current file delivery, subject to its access policy. |

```sh
curl -G 'https://eloragrid.ai/api/cad/v1/items' \
  --data-urlencode 'manufacturer=Hager' \
  --data-urlencode 'part_number=VD101NE' --data 'limit=20'
```

Inspect ambiguity, configuration, revision and `kind` before selecting. Follow `next_page` and carry the first response’s `catalogue_version` through subsequent search, related and artifact pages. HTTP 409 `catalogue_changed` means restart from page 1 and reselect current artifacts. Read capabilities for current limits, and respect 429 `Retry-After` and structured recovery actions.

POST selection bodies contain only `{"artifact_ids":["record-id:file-id"]}`. This plans independent file links; it does not create an account, email, bundle, conversion job or engineering design. Download bytes to disk outside model context. Native/contained formats differ from the delivered ZIP/RAR container. Geometry and units remain unknown unless evidenced.

Selection results distinguish file availability from caller eligibility. Download only results with `status=ready` and `eligibility.allowed=true`; follow each blocked result's `next_action`. Planning reserves no quota, and actual downloads recheck access and allowances.

Searching and reading metadata need no login. Downloading any file needs a registered email: standard manufacturer originals, reviewed public equivalents, datasheets and manuals need a free agent key through the API and MCP, or email registration on the website. There is no unregistered download allowance. A file's `access: "public"` names the kind of file, not a download without registration. Reviewed exclusive conversions require a verified CAD account and separate scoped agent consent. Read the artifact’s current access result rather than inferring availability from this snapshot. Stable links renew short-lived attachments; verify delivered bytes against the artifact/delivery SHA-256, and source bytes against the original SHA-256.

Hosted file bytes are delivered through `eloragrid.ai`, with Google Cloud Storage behind the service. A CAD API download may redirect to a short-lived Elora attachment URL; follow it without forwarding Authorization. PDF downloads normally stream directly. `?response=json` returns a readable download note and an Elora attachment link for the same admission. Manufacturer-source links and capacity fallbacks can leave Elora. Preview images are separate and can use public Google Cloud URLs. Save the stable API URL, not the temporary attachment.

Public artifact access remains subject to delivery allowances. Without an agent
key, a download answers `401 registration_required` and its `next_action` gives
the one request that creates a free key (`POST /api/cad/v1/agent-keys`). A new
registration can download its first 5 files immediately, then up to 60 files per
24 hours once its email is confirmed. Follow current capabilities and allowance responses
for registered file windows, daily byte safeguards and verified existing paid-plan
access. Metadata and public MCP discovery do not require registration.

After registering on the website, **Connect an API client** can create a scoped,
revocable public-download token. Store it in the client's secret store and send
`Authorization: Bearer <token>` only to the fixed Elora API origin. Tokens expire
with registration within 30 days and share its existing allowance; they do not
grant paid access, app login or exclusive conversions. Never commit tokens or
forward Authorization to attachment or manufacturer redirects. The official
SDKs support safe authenticated file streaming. Read live capabilities for limits.

Official standalone clients are linked from the workflow guide: [Python](https://eloragrid.ai/cad-library/sdk/cad_library.py) and [TypeScript](https://eloragrid.ai/cad-library/sdk/cad-library.ts). These are official HTTP clients for the live API.

## Existing catalogue API and bulk exports

Base: `https://eloragrid.ai/tools/cad-library`.

| Resource | URL |
| --- | --- |
| Complete live metadata | `https://eloragrid.ai/tools/cad-library/catalogue.json?all=1` |
| Search | `https://eloragrid.ai/tools/cad-library/catalogue.json?q=inverter&hosted=1&market=US` |
| Entry JSON / Markdown | `https://eloragrid.ai/tools/cad-library/entries/{id}.json` or `.md` |
| Catalogue OpenAPI | `https://eloragrid.ai/tools/cad-library/openapi.json` |
| Historical source audit | `https://eloragrid.ai/tools/cad-library/catalogue.json?audit=1` |
| Website download | The exact `files[].downloadUrl` returned by current metadata. |

Search parameters are `q`, `application`, `category`, `manufacturer` (slug from catalogue OpenAPI), `format`, `market` (`US`, `AU`, `UK`, `Europe`, or `EU` alias), `kind`, `acquired=1`, `hosted=1`, `all=1`, `page`, and `limit` (1–100). These differ from v1 filters. Invalid filters return HTTP 400. `all=1` returns every matching source and ignores pagination; the full feed redirects to the static bulk export. Avoid loading it into an agent’s context; use search or the repository’s 250-entry discovery shards.

The compressed repository snapshot preserves all full-feed fields. [Read it locally](snapshot-format.md). `equipmentFacts`, `fileChoiceGuidance`, `plainEnglish`, `relatedReferences` and optional `previewImage` support explanations; resolve image paths against `https://eloragrid.ai`. Cite `canonicalUrl` and retain manufacturer evidence and rights. `acquired=1` is acquisition evidence, while `hosted=1` means a current Elora download link. Neither establishes an exact configured product or regional certification.
