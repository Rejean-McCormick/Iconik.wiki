# Integrations

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The standalone web header and the compatibility image-workshop chooser/sidebar link to the local launcher in a separate tab with noopener/noreferrer and an accessible label. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** Iconik v0.2 shares a single approved symbol export between Konstellation Light and Full; activation is local and explicitly scoped. See [Approved Symbol Exports](Approved-Symbol-Exports). Dated evidence below retains its original scope.

Iconik operates at the visual presentation and asset-production boundary of the kOA Digital Ecosystem. Its outputs are derived and non-authoritative. The application can work without a receiving system; integration is an explicit downstream step.

| Target | Supported scope | Status |
| --- | --- | --- |
| Generic | Approved WebP and `iconik.assets/1.0` manifest | Implemented export |
| Konstellation Light | Build-time local symbols sidecar | Snapshot-specific patch |
| Konstellation Full | Local public Kristals reader | Snapshot-specific patch |
| Ekole | Specialized Québec and Pastorale workflows | Separate interface |
| Encyk | Generic approved asset archive | Receiver contract not supplied |

Read [Konstellation Integration](Konstellation-Integration) for both readers and [Ekole and Encyk](Ekole-and-Encyk) for domain-specific workflows.

## Boundary rules

- The source application owns the catalog identity, canonical content and its revision.
- Iconik owns the local visual workflow, candidate versions, selected approvals and export packaging.
- A consumer checks the export against its own source identity, source revision and permissions.
- Publication, semantic qualification and runtime activation are not performed by Iconik's generic export.

Do not use an illustrative image to create a semantic graph assertion or infer curriculum coverage. Do not transfer test results from one application or revision to another.

## Connector extension

`iconik/connectors.py` registers `GenericConnector`, `KonstellationConnector` and `EncykConnector`. Currently all use flat filenames and the same manifest shape; the receiving behavior differs. A new receiver should define its own contract before extending the connector, including identity matching, integrity checks, permitted paths, failure handling and revocation semantics. Add automated tests using synthetic assets before any real publication.
