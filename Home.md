# Iconik — Universal Visual Asset Studio

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The current standalone and Ekole compatibility web surfaces expose an explicit local Wormhole navigation link; export/approval authority is unchanged.
>
> **Version/scope: ** v0.2 (local visual asset studio). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** Iconik v0.2 shares a single approved symbol export between Konstellation Light and Full; activation is local and explicitly scoped.

- [Approved Symbol Exports](Approved-Symbol-Exports)

Iconik is an independent, local-first application for producing and reviewing visual assets from concept catalogs. It brings art direction, editable compositions, image import, optional AI generation, version selection, human approval and connector-based export into one workspace.

**Documentation baseline:** Iconik v0.2. [Source repository](https://github.com/Rejean-McCormick/Iconik).

## What Iconik does

- Organizes visual work into isolated projects and stable concept identifiers.
- Imports UTF-8 CSV catalogs and existing images, independently of AI services.
- Generates candidates with Replicate FLUX.2 Klein 4B, Klein 9B or Pro.
- Normalizes images to square WebP assets; optional local background removal.
- Retains image versions and lets a reviewer approve one version per concept.
- Exports approved assets with source references and SHA-256 integrity metadata.

## Where to start

| I want to… | Read |
| --- | --- |
| Install and open the application | [Getting Started](Getting-Started) |
| Create a catalog and define art direction | [Projects and Catalogs](Projects-and-Catalogs) |
| Import or generate images | [Image Production](Image-Production) |
| Review, approve and export assets | [Review and Export](Review-and-Export) |
| Use assets in another application | [Integrations](Integrations) |
| Understand storage and code | [Architecture](Architecture) |
| Maintain or diagnose a local installation | [Operations and Troubleshooting](Operations-and-Troubleshooting) |

## Authority and scope

Iconik produces **derived visual assets**, not canonical knowledge, semantic assertions, curriculum decisions or publication approvals. Image approval selects a visual version for export; it does not grant rights to distribute it. Receiving systems retain their own validation, permissions and publication gates.

Iconik runs on a local loopback server. It is not a hosted multi-user service or an offline AI generator. The core interface is in English; catalog content and specialized Ekole workflows may use their domain language.
