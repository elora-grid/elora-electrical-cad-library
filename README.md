# Elora Equipment Library

Open catalogue of official manufacturer CAD, BIM and electrical engineering drawing sources for switchboards, switchgear, switchrooms, generators and microgrids. The live Equipment Library also provides verified datasheets and manuals. Public discovery is free for engineers and AI agents; file delivery follows current registration and allowance policies.

**[Search and download CAD on Elora](https://eloragrid.ai/tools/cad-library)** · [Full JSON (gzip)](data/catalogue.json.gz) · [Equipment directory](equipment/README.md) · [Agent guide](docs/agents.md)

The current snapshot contains **95,069 catalogue entries**, **438 manufacturers**, **19 equipment categories**, and **118,689 public Elora download entries** representing **72,236 distinct hosted originals**. [Snapshot hashes and counts](data/manifest.json)

## Find CAD

- [Equipment index](equipment/README.md): one readable page per source, with manufacturer links, available files and rights evidence.
- [Compact discovery index](data/index.json): category indexes in chunks of at most 250 records, with exact Markdown and live JSON links.
- [Catalogue JSON (gzip)](data/catalogue.json.gz): complete lossless bulk metadata including equipment facts, plain-English guidance, preview-image links, related GA references, stable Elora download URLs, checksums and revisions. Decompress it before JSON parsing; use the compact index for retrieval.
- [Catalogue CSV](data/catalogue.csv): one row per source. [Files CSV](data/files.csv): one row per listed file.
- [API guide](docs/api.md), [MCP connection guide](docs/mcp.md), [OpenAPI](openapi.json), and [JSON Schema](schema/catalogue.schema.json): machine access and current rollout discovery.
- [Coverage audit](https://eloragrid.ai/tools/cad-library/coverage): collection gaps and acquisition priorities.

The snapshot includes **1175 individually identified drawing entries** and **52641 entries with preview-image links**. Each equipment page links to its exact live Markdown/JSON exports, manufacturer sources and related drawing references.

The feed lists **137,042 files** in total. Artifact decisions are recorded separately: **133,116 public**, **3,183 requiring a CAD account** and **743 requiring review**. A public classification alone does not mean a hosted attachment is available.

Preview images and interactive 3D controls are served by the canonical website. This repository contains metadata, readable explanations and links; no CAD or model binaries.

Counts above describe the full published catalogue. The separate source-register audit covers 329 earlier records and excludes later drawing-level and curated additions; its totals are not the full catalogue totals.

## Equipment coverage

Switchboards and LV/MV/HV switchgear; breakers and accessories; enclosures, busbar and fabrication hardware; protection, metering, automation, wiring and terminals; auxiliary power and UPS; cooling, ventilation, power quality and drives; transformers and earthing; generators, alternators and auxiliaries; batteries and PCS; solar and inverters; communications, cable management and switchroom services.

USA, Australia, UK and Europe have equal research priority. Market tags support discovery; they do not establish product-level regional parity or IEC/UL certification. The collection is expanding and is not exhaustive SKU or assembly coverage.

## API and MCP access

Start with [Elora API & MCP](https://mcp.eloragrid.ai/docs) or [live discovery](https://eloragrid.ai/.well-known/cad-library.json). Use the HTTP API directly for catalogue queries, or connect an MCP client to `https://mcp.eloragrid.ai/mcp` for public equipment and authenticated workspace tools. The [official MCP guide](https://mcp.eloragrid.ai/docs/agents.md) owns setup, permissions, credits and the running tool inventory. [API examples](docs/api.md) · [MCP overview](docs/mcp.md).

The [versioned contract](openapi-v1.json) describes workflows that find exact equipment, CAD files, datasheets and manuals, then select downloads. Searching and reading metadata need no login. Downloading any CAD file, datasheet or manual needs a registered email: a free agent key through the API and MCP (`POST /api/cad/v1/agent-keys`), or a one-time email registration on the website. There is no unregistered download allowance. A new registration can download its first 5 files immediately, then up to 60 files per 24 hours once its email is confirmed; read [live capabilities](https://eloragrid.ai/api/cad/v1/capabilities) for current limits. Exclusive conversions require a verified account and scoped consent. Downloading a prepared file does not start a conversion job.

## Use with an AI agent

Read [docs/agents.md](docs/agents.md), then search the JSON catalogue or live API. Return canonical equipment pages and stable `downloadUrl` values. Preserve manufacturer attribution and per-file rights information. Do not treat a family archive or manufacturer portal as an exact configured product.

```sh
npm run search -- --query "inverter" --market US --hosted
npm run sync
npm run validate
npm test
```

[Bulk snapshot format and decompression](docs/snapshot-format.md). `data/catalogue.json.gz` replaces the previous uncompressed file because the complete feed exceeds GitHub’s per-file limit; all metadata fields are retained. The search command reads it directly.

Node.js 22 or newer is required for the scripts. No dependencies or API keys are needed to search, validate or refresh the catalogue. A GitHub workflow checks contributions. The Refresh public catalogue workflow checks periodically for catalogue-version or API-contract changes and can also run manually after publication; unchanged snapshots produce no commit.

## Downloads and drawing requests

Hosted CAD files, datasheets and manuals are delivered through eloragrid.ai for website and API clients. Google Cloud Storage holds the files behind the service. Stable Elora download routes may issue a short-lived Elora attachment link; retain the stable route, not the temporary link. Official manufacturer-source links and capacity fallbacks can leave Elora. Preview pictures may use approved public Google Cloud image URLs. This repository stores descriptions, provenance and links, not the CAD/PDF files. Follow current registration, account and format-request steps on the equipment page; contact details are private.

The bulk export is a compressed directory of catalogue information and links, not a bundle of CAD files or PDFs. Use the live search API for individual lookups. Internally, reviewed catalogue changes are published as JSONL changesets into Cloud SQL; that publishing format is separate from public JSON responses and this gzip snapshot.

## Licensing

Elora-authored catalogue metadata and documentation, including any database rights Elora holds in its compilation, are [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Attribute “Elora Grid AI — Official Electrical CAD Library” and link to https://eloragrid.ai/tools/cad-library. Scripts and tests are [MIT](LICENSES/MIT.txt).

Manufacturer CAD, publisher text, trademarks and third-party material retain their respective rights. The catalogue licence does not license those files. `redistribution` is recorded as `permitted`, `unknown` or `restricted`; unknown remains unknown. Original and delivered-file checksums are separate. Explicit restrictions retain official publisher routes. [Licensing scope](LICENSE.md)

## Contribute

Report a [missing official source](https://github.com/elora-grid/elora-electrical-cad-library/issues/new?template=missing-source.yml), [broken link or revision](https://github.com/elora-grid/elora-electrical-cad-library/issues/new?template=broken-link.yml), or [rights correction](https://github.com/elora-grid/elora-electrical-cad-library/issues/new?template=rights-correction.yml). Include the official manufacturer evidence and exact model where available. Never upload customer drawings or private project files. Read [CONTRIBUTING.md](CONTRIBUTING.md).

The public website feed is the source of truth. Use each entry’s canonicalUrl as the preferred citation link; this is publisher guidance, not an HTML canonical directive or a guarantee of search-engine selection. Generated indexes and equipment pages are refreshed from that feed; accepted source corrections should be incorporated there before regeneration.
