# Approved Symbol Exports

**December 7, 2026 snapshot review.** Iconik v0.2 shares a single approved symbol export between Konstellation Light and Full; activation is local and explicitly scoped.

## One catalog, two readers
The Konstellation · Light + Full project ships 126 catalog entries. Full and Light use project ID `konstellation-light` and an `iconik.assets/1.0` manifest containing only images approved at export time. Export a fresh ZIP and replace the entire local export directory; do not merge stale files. Revocation does not rewrite already exported ZIPs.

## Full reader
The connector targets the public Kristals reader, not private v11 views, Astrolabe or permissions. `slug`, `source_ref` and `surface_digest` must match. WebP bytes, size and SHA-256 are verified; a missing/invalid manifest yields normal rendering and modified files are not served. Full still requires its remote semantic source data. `KONSTELLATION_ICONIK_SYMBOLS` enables the explicit local profile, not deployment.

## Other workflows
The specialized Québec/Pastorale tools open separately. Raster media are omitted from the snapshot; recover existing references from the local installation. Back up `workspace` and preserve approved exports. Run the local unit suite and `node --check web/app.js`; provider calls and receiving owner deployment remain outside the local check.

## Repository evidence

- `README.md`
- `connecteurs/konstellation-complet/README.md`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
