# Documentation sources

This file documents how the docs.vertama.com site is sourced — where each
document is authored canonically, where mirror copies live, and how content
moves between repositories.

It is not part of the published documentation site (it lives at the repo
root, outside the `docs/` tree). It serves two audiences: contributors who
need to know where to make edits, and the eventual sync automation that
will replace today's manual mirroring.

## The model

Documentation lives in the repo that owns the subject it describes:

- This repo (`Vertama-GmbH/docs`) is the **publishing layer**. It only
  authors content that is purely product positioning — narrative about
  products that doesn't trace to a specific codebase.
- Other repos own engineering content (specs, architecture rationale,
  wire contracts) and customer-facing manuals tightly coupled to a
  product's UI or operations.
- Content that originates in another repo and surfaces here is **mirrored**
  — manually for now, automatically later. The mirror is never the
  authoritative copy.
- Some content does **not** mirror here at all because it travels with its
  own delivery vehicle (e.g. an operations manual shipped with a binary).

Multi-language convention: files without a language suffix are the default
language (English). Files with a `.<lang>.md` suffix are localized versions.
The `mkdocs-static-i18n` plugin renders a language switcher in the header
and falls back to the default language when a translation is missing.

## Provenance table

| Document | Path here | Canonical source | Mirror? | Sync mechanism |
|---|---|---|---|---|
| V.connect intro | `V.connect/index.md` | this repo | canonical | n/a |
| HL7-Anbindung (DE) | `V.connect/HL7/index.de.md` | this repo | canonical | n/a — one-time adoption from `Vertama-GmbH/elim` → `docs/external/hl7/hl7-anbindung.md` @ `37b54dcc5` (drafts-only convention: the elim copy is a handoff draft, removed after adoption; this repo is canonical since) |
| HL7 Integration (EN notice page) | `V.connect/HL7/index.md` | this repo | canonical | n/a — stub pointing at the German version |
| Fremdaufruf Overview (EN) | `V.connect/Fremdaufruf/overview.md` | this repo | canonical | n/a |
| Fremdaufruf Übersicht (DE) | `V.connect/Fremdaufruf/overview.de.md` | this repo | canonical | n/a |
| Fremdaufruf URL-Builder (EN notice page) | `V.connect/Fremdaufruf/url-builder.md` | this repo | canonical | n/a — stub pointing at the German version |
| Fremdaufruf Architecture | `V.connect/Fremdaufruf/solution-outline.md` | `mcp-health/V.connect` → `fremdaufruf/solution-outline.md` | yes | manual copy — transform on sync: the source links `specification.md` and `../2fa/findings.md` as siblings, which they are in that repo but not here. Neither is published; replace both with prose naming the file and the repo, as the mirrored copy does |
| Fremdaufruf URL-Builder (DE) | `V.connect/Fremdaufruf/url-builder.de.md` | `Vertama-GmbH/elim` (historical name; the V.ap repo) → `docs/external/v.connect/fremdaufruf/url-builder.md` | yes | manual copy — note: the source now writes cross-references as absolute `docs.vertama.com` URLs (V.ap-side readers cannot resolve paths in this repo). On sync, re-base them to repo-relative `.md` paths so MkDocs keeps validating them at build time; this replaces the earlier re-basing of broken relative paths after the V.connect uplift (2026-08) |
| Fremdaufruf Betriebshandbuch | — | `mcp-health/V.connect` → `fremdaufruf/manual/index.html` | **no** — ships with binary; admin listener serves it at `/admin/manual/` | n/a |
| Folder-Sync-Handbuch (DE) | `Products/DIVI/folder-sync-handbuch.de.md` | this repo | canonical | n/a |
| Folder Sync Guide (EN notice page) | `Products/DIVI/folder-sync-handbuch.md` | this repo | canonical | n/a — stub pointing at the German version |
| Fremdaufruf Präsentation (DE) | `V.connect/Fremdaufruf/presentation/` | `mcp-health/V.connect` → `fremdaufruf/presentation/` | yes | `make sync-fremdaufruf-deck` — pulls the self-contained reveal.js deck from V.c, strips `<aside class="notes">` speaker-note blocks (presenter guidance not intended for the public site) via `scripts/strip-notes.py`, copies brand assets and images unchanged. Note: the deck links absolute `docs.vertama.com/Products/V.connect/…` URLs — served via redirect stubs since the uplift; fix upstream in V.c at next deck revision |
| DIGT API Tutorial | `Products/DIGT/api-tutorial.md` | this repo | canonical | n/a — not to be confused with the German draft `Vertama-GmbH/elim` → `docs/external/digt/api-guide.md`, a separate document never adopted here |
| DIGG API Tutorial | `Products/DIGG/api-tutorial.md` | this repo | canonical | n/a — its error section follows the DIGT tutorial's since DIGG answers with problem details (2026-11-14) |
| ZEAG API Tutorial | `Products/ZEAG/api-tutorial.md` | this repo | canonical | n/a |
| DIVI API Tutorial | `Products/DIVI/api-tutorial.md` | this repo | canonical | n/a |
| DUBA API Tutorial | `Products/DUBA/api-tutorial.md` | this repo | canonical | n/a |
| ELIM API Tutorial | `Products/ELIM/api-tutorial.md` | this repo | canonical | n/a |
| ELIM+ Integration Guide, Migration v0.2 → v0.3 | `Products/ELIMPLUS/integration-guide.md`, `Products/ELIMPLUS/migration-v0.2-to-v0.3.md` | this repo | canonical | n/a |
| Magic Token Link (MTL) | `Authentication/magic-token-link.md` | this repo | canonical | n/a — describes V.ap's link for partners; the mechanism is V.ap's (`Vertama-GmbH/elim` → `web/magic/`, `docs/architecture/identity.md`). Rewritten 2026-11-14 to the link as it is; states the link's limits without numbers, by rule |
| Basic Auth Login (BAL) | `Authentication/basic-auth-login.md` | this repo | canonical | n/a — a retirement note: V.ap removed the `/bal/` door in September 2026 |
| OpenAPI specs | `Products/{BELIM,DIGG,DIGT,DIVI,DUBA,ELIM,ELIMPLUS,ZEAG,web}/api.yml` | `Vertama-GmbH/elim` → `src/main/resources/de/vertama/<product>/api.yml`; DUBA from `duba-v1.yml` (served by V.ap's Swagger UI, which the nav links per product) | yes | `make sync-specs` — `scripts/sync-specs.sh` takes each spec from a commit of the V.ap repo, by default the newest `prod-*` tag, so the site shows what production runs; `REF=<tag or commit>` overrides. Unchanged copies, except that DUBA's `$ref` to `web/api.yml` is re-based to `../web/api.yml` (in V.ap that spec sits one level above the others). Run after a promote. Last synced from `prod-20261114-213718` (`bbfc840bf`) |
| XÖV code lists | `Products/xoev/codelists/*.yml` | `Vertama-GmbH/elim` → `src/main/resources/de/vertama/xoev/codelists/` | yes | `make sync-specs` — only the lists the synced specs reference (`../xoev/codelists/…`) |
| ELIM+ OpenAPI spec v0.2.0 (previous) | `Products/ELIMPLUS/api-v0.2.0.yml` | this repo | canonical | n/a — a frozen snapshot kept for the migration guide; deliberately not synced |
| Problem types (pointer page) | `problems/index.md` | this repo | canonical | n/a — a pointer only: the type pages are served by V.ap itself under `/api/docs/problems/…`, authored in `Vertama-GmbH/elim` → `src/main/resources/de/vertama/<product>/problems/` next to the code that names the types (elim ADR-010, amendment 2026-11-14). The per-product nav entries "Problem Types (V.ap)" are external links to V.ap's index, like the Swagger links |
| Systemanforderungen (pointer page) | `Reference/system-requirements.md` | this repo | canonical | n/a — a pointer only: V.ap serves its system requirements itself at `/docs/browsers`, public, authored in `Vertama-GmbH/elim` → `src/main/resources/de/vertama/docs/pages/browsers.md` next to the code that sets the browser floor (elim ADR-018, root plan rung 20). Until 2026-12-05 the page here held its own text, which still named the floor from before Tailwind 4 |

URL history: `Products/V.connect/*` moved to top-level `V.connect/*` in the
2026-08 nav restructure (V.connect uplift), and `how-to/folder-sync-handbuch`
moved into the DIVI vertical (`Products/DIVI/folder-sync-handbuch`, German
now as `.de.md`) — DIVI is its only user. Old URLs keep serving through
redirect stubs written by `scripts/hooks/redirects.py` at build time.

One deliberate exception: the 13 problem-type pages (`problems/validation-error`,
`Products/{DIGT,ELIM,ELIMPLUS,ZEAG}/problems/*`) were removed on 2026-11-14
without stubs. They did not move: V.ap no longer sends their URLs as names,
and its own pages replace them.

## Internal mirror points

Not published here, but tracked because the cross-repo dependency is real
and the next sync needs to know what to preserve:

| Artifact | Path | Canonical source | Sync mechanism |
|---|---|---|---|
| Fremdaufruf Presentationsfolien — URL-Builder Screenshots | `mcp-health/V.connect` → `fremdaufruf/presentation/images/{04-platzhalter-edit, 05-aktuelle-vorlage}.png` | `Vertama-GmbH/elim` → `docs/external/v.connect/fremdaufruf/images/` | manual copy; refresh when V.ap URL-Builder UI changes |

## Transition state

The current mirror-by-manual-copy state is intentional V1 behavior, not the
long-term target. The end state varies per document:

- **The URL-Builder doc** is the first candidate for a transition to **live
  link**. Once V.ap serves its own documentation directly (the V.ap
  application already serves OpenAPI; documentation can follow), this
  site's URL-Builder page becomes a thin pointer to the V.ap-hosted
  authoritative version. No mirror, no drift, ownership = publication.
- **The problem-type pages** made that move first (2026-11-14): V.ap serves
  them next to the code that names the types, and this site keeps one
  pointer page and links. Ownership = publication.
- **The system requirements** followed (2026-12-05): V.ap serves them at
  `/docs/browsers`, next to the code that sets the browser floor, and this
  site keeps one pointer page.
- **The OpenAPI specs** moved from manual copy to scripted mirror
  (2026-11-14, `make sync-specs`): from a production commit, never from a
  working tree, so the site cannot get ahead of what runs.
- **The Architecture doc** is a candidate for **automated mirror** (e.g.
  `mkdocs-multirepo-plugin` pulling at build time, or a CI sync). Both
  ends remain markdown; only the sync mechanism upgrades.
- **The Betriebshandbuch** is a different model entirely: it travels with
  its delivery vehicle (the binary). Not mirrored here; Vertama supplies
  it on request prior to deployment for IT-security review.

## When to update this file

- Adding a new doc to the site: add a row.
- Renaming or moving a doc: update the row.
- Moving canonical source between repos: update the canonical column.
- Removing a doc: remove the row.
- Designing sync automation: this file is the spec.
