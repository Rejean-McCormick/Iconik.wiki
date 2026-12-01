# Projects and Catalogs

## Project model

A project has a stable identifier, display name, art direction, output size and connector. It owns its own tasks, image versions, approvals and exports. Creating a new project does not change an existing one.

The default workspace initializes `konstellation-light` (shared by Light and Full) and an empty `encyk` project. Existing project catalogs are preserved on startup.

### Create a project

Open **New project**, enter an identifier, name, connector, output size and art direction, then click **Create project**. Identifiers must begin with a lowercase ASCII letter or digit and may contain lowercase ASCII letters, digits, hyphens and underscores (1–100 characters). The UI offers 256, 384, 512 and 768 pixels; the Python store also accepts 1024 pixels. Default size is 512.

The current UI defines art direction at project creation; composition is editable per concept. It does not expose a project settings editor.

## CSV catalog format

Use UTF-8, with a header and either semicolons or commas. Only `id` and `label` are required. Quote fields containing the chosen delimiter or line breaks.

```csv
id;label;context;composition;source_ref;surface_digest
agriculture;Agriculture;Food production;A seedling and a small spade;;
music;Music;Creative expression;A compact musical instrument;;
```

| Field | Purpose |
| --- | --- |
| `id` | Stable concept identifier; unique in the import. |
| `label` | Non-empty display name. |
| `context` | Optional semantic context for visual direction. |
| `composition` | Optional description of the visual arrangement. |
| `source_ref` | Optional reference to the originating concept or state. |
| `surface_digest` | Optional source revision digest for receiver-side matching. |

For generic projects, source fields may be empty. For Konstellation, use the real source reference and digest from the verified catalog; never invent them.

Imports merge by ID rather than replacing the whole catalog. An existing non-empty `source_ref` cannot be changed by reimport. Duplicate IDs or blank labels are rejected. Reimport can overwrite composition/context and update `surface_digest`; it does not automatically invalidate an approved image. Review and revoke or regenerate stale approvals after a source revision changes. Up to 20,000 rows per import are accepted by the store.

## Art direction

Favor recognizable silhouettes, a small number of elements, coherent materials and consistent framing. Project style is appended to the concept label, context and composition when generating a prompt. Use the concept card's composition field for visual specifics rather than modifying canonical source content.

Next: [Image Production](Image-Production).
