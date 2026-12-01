# Ekole and Encyk

## Ekole

The **Ekole · Québec and Pastorale** button opens the specialized educational workflows separately from the universal project gallery. The implementation is under `compat/ekole/` and includes existing domain-specific catalog, character, prompt and image-production functions.

These workflows retain their own data, repository paths, language and budget controls. The main Iconik interface is English; the specialized Ekole interface is not fully translated. Do not assume that generic Iconik projects share the specialized budget counter or write directly into Ekole catalogs.

Before using the specialized workflows, configure the actual local Ekole paths, preserve existing reference images and authorized domain data, and review the destination before injection or publication. Raster media may not be present in a source-only snapshot. Back up the specialized data separately from the main `workspace/` directory.

## Encyk

The default `encyk` project provides a starting point for concept-based visual work. Import a catalog, set compositions, create candidates, review and export approved assets using the Encyk connector.

The current Encyk connector uses the generic `iconik.assets/1.0` export format. A dedicated receiving contract, import automation and end-to-end validation are not established in the supplied implementation. Treat the ZIP as a handoff artifact, not evidence of successful ingestion.

Before automating an Encyk handoff, define source identity, revision matching, asset rights, manifest validation, approval scope, removal and publication responsibilities. Keep canonical entries separate from their visual assets.
