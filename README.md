# AI Digital Product Engine

Local-first operating files for turning verified MPC and technical assets into Gumroad-ready products.

This repository contains historical local-first build and listing templates. It intentionally excludes source DOCX files, raw drafts, generated PDFs, and private product assets.

**Current store:** [Ohms | Over | Amps on Gumroad](https://ohmsoveramps.gumroad.com). First Track Fast is free ($0 or an optional tip). Use the live catalog, not the older price or description values stored in the templates. Do not run a metadata push from the legacy excerpt JSON against the live product.

## Product Catalog

| Product | Price | Type | Status |
| --- | ---: | --- | --- |
| [The MPC Codex: First Track Fast](https://ohmsoveramps.gumroad.com/l/ulrcb) | Free ($0+) | PDF + EPUB | Published |
| MPC Library Cleanup Audit | $79 draft price | Manual service | Unpublished draft |
| MPCLII Vault loop packs | TBD | ZIP loop packs | Pending audio clearance |

## Setup

Required free/local tools:

```bash
brew install pandoc
```

This Mac already has a TeX/XeLaTeX install used by `build_product.py`. If another machine does not, install a free TeX distribution before rebuilding PDFs.

The PDF builder does not require WeasyPrint, Docker, cloud servers, or paid software.

## Rebuild The PDF

The private source files must exist locally first:

- `~/digital-product-engine/drafts/ch01.md`
- `~/digital-product-engine/drafts/ch02.md`

Then run:

```bash
python3 ~/digital-product-engine/build_product.py
```

Output:

```text
~/digital-product-engine/dist/mpc-codex-first-track-fast-v1.pdf
```

## Storefront Workflow

1. Check [First Track Fast](https://ohmsoveramps.gumroad.com/l/ulrcb) and the live [MPC Codex](https://ohmsoveramps.gumroad.com/l/hxswi), [free companion sampler](https://ohmsoveramps.gumroad.com/l/tzvan), and [complete collection](https://ohmsoveramps.gumroad.com/l/qhoaoo).
2. Treat the JSON listings and upload checklist as historical reference, not a release manifest.
3. Keep `STOREFRONT.md` aligned with the verified live store.

## Gumroad Pages CLI

`gumroad_pages.py` manages the JSON listing files in `gumroad/`. Gumroad's API
cannot create products or upload files (dashboard only), so `create`/`preview`
stay local and `push` only syncs metadata to a product you already created
manually.

```bash
export GUMROAD_ACCESS_TOKEN=...   # app.gumroad.com/settings/advanced

python3 gumroad_pages.py list                    # GET /v2/products
python3 gumroad_pages.py create mpc-loop-packs    # scaffold gumroad/mpc-loop-packs.json
python3 gumroad_pages.py preview mpc-codex-excerpt   # render local JSON, no network call
```

The `push` command writes live metadata, including pricing. The archived `mpc-codex-excerpt.json` is not the current offer. Do not push it. Reconcile any local template with the live listing before using a write command.

`push` cannot touch the downloadable file or cover image, and `tags[]`
support is unverified against the live API -- it prints the raw response so
you can confirm what actually changed.

## Git Safety

Ignored by design:

- `dist/`
- `raw/`
- `drafts/`
- `build/`

Those folders may contain source IP, generated private assets, or rendered products that should not be public by default.
