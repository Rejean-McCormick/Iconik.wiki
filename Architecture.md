# Architecture

## Reviewed visual assets and consumer activation

A concept catalog establishes the design context, not publication rights. The local core stores prompts, imported/generated variants and review state; the connector exports the selected approved asset. The v0.2 symbol export is shared by Konstellation Light and Full. The receiving application applies it explicitly in its local scope; an approved image is not an approved semantic assertion or universal publication permission.

Separate the source project, normalized version, review decision, export and consumer activation. A provider failure does not confer approval on another variant. Core and loopback routes are separate from the compatibility catalog. See [Approved Symbol Exports](Approved-Symbol-Exports) and [Konstellation Integration](Konstellation-Integration).

### Snapshot code landmarks (static review)

- `iconik/core.py` — `ident`, `write_json`, `read_json`, `sha`
- `iconik/server.py` — `batch`, `Handler`, `main`
- `iconik/connectors.py` — `GenericConnector`, `KonstellationConnector`, `EncykConnector`, `export_project`
- `connecteurs/konstellation/appliquer.py`
- `connecteurs/konstellation-complet/appliquer.py`
- `tests/test_core.py` — `Core`

Owner documentation: `README.md`, `connecteurs/konstellation-complet/README.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

Iconik v0.2 uses a Python local server and a browser interface built with plain HTML, CSS and JavaScript. There is no required database service or frontend build step for the core application.

```mermaid
flowchart TD
  C[Concept catalog] --> S[Project store]
  U[Local browser UI] <--> A[Loopback HTTP server]
  A <--> S
  A --> G[Generation orchestration]
  G --> R[Replicate provider]
  R --> N[Image normalization]
  U --> A
  A --> N
  N --> S
  S --> V[Version review and approval]
  V --> E[Connector export ZIP]
  E --> D[Receiving application]
```

| Path | Responsibility |
| --- | --- |
| `iconik/core.py` | Project and task persistence, prompts, image normalization, versions, approval and orchestration. |
| `iconik/server.py` | Loopback HTTP routes, session validation, batch lifecycle and specialized workflow launch. |
| `iconik/connectors.py` | Approved asset packaging and manifest creation. |
| `web/` | Browser gallery, controls and styling. |
| `catalogues/` | Supplied sample and Konstellation catalogs. |
| `connecteurs/` | Snapshot-specific target patches and installers. |
| `compat/ekole/` | Specialized workflows and shared provider transport. |
| `tests/test_core.py` | Local core smoke tests. |

## Storage

```text
workspace/
  projects/
    <project-id>/
      project.json
      tasks.json
      records/<concept-id>.json
      images/<sha256>.webp
      exports/approved.zip
```

Project configuration and task metadata are JSON. Each record contains a version list and an approved digest or `null`. A version records its digest, provider, prompt, creation time, byte length, size and cutout setting. Identical normalized bytes share the same content-addressed file within a project; repeated identical versions are not added again to a concept record. JSON writes use temporary files and replacement; the store uses an in-process lock. This is not a distributed or multi-process database.

## Trust model

The server binds to `127.0.0.1` on an available port. POST routes require a per-process session token and reject unexpected supplied origins. There is no multi-user authentication or fine-grained authorization; local users/processes with access to the server or workspace are trusted. Do not expose the server to the public internet. Provider tokens are passed to generation at runtime. Prompts and derived assets can contain sensitive content; inspect before sharing.

See [Local API](Local-API) for route details and [Operations and Troubleshooting](Operations-and-Troubleshooting) for maintenance.
