# Local API

This is an implementation reference for v0.2, not a stable public API commitment. The server binds `127.0.0.1` with port `0` (OS-selected port), prints the URL and opens the browser. Read routes do not require the mutation session header; `/api/init` returns the in-process session token. This is a local trust boundary, not authentication for a shared host. Requests are JSON except static assets, images and ZIP downloads.

## Read routes

| Method and path | Purpose |
| --- | --- |
| `GET /` | Application interface. |
| `GET /app.js`, `/style.css` | Static resources. |
| `GET /api/init` | Session token, projects and batch state. |
| `GET /api/tasks?p=<id>` | Project and concept inventory with version records. |
| `GET /api/status` | Global batch state (`active`, `message`). |
| `GET /api/image?p=<id>&i=<concept>&v=<digest>` | Stored WebP for a known version. |
| `GET /api/export?p=<id>` | Existing `approved.zip` (does not rebuild it). |

## Mutation routes

Use `Content-Type: application/json` and `X-Iconik-Session: <session>` from `/api/init`. A supplied Origin must equal the server's loopback origin. The request body must be non-empty and no larger than 24 MiB. In the following table, `p` is the project ID and `i` is the concept ID.

| POST path | JSON fields | Effect |
| --- | --- | --- |
| `/api/create` | `p`, `label`, `style`, `size`, `connector` | Create project. |
| `/api/import` | `p`, `csv` | Merge a CSV catalog. |
| `/api/edit` | `p`, `i`, `composition` | Save composition. |
| `/api/upload` | `p`, `i`, `data`, optional `cutout` | Import base64 image and save version. |
| `/api/approve` | `p`, `i`, `version` (digest or `null`) | Set or clear approval. |
| `/api/generate` | `p`, `ids`, `engine`, optional `token`, `cutout`, `reference` | Start sequential generation; reference is base64. |
| `/api/stop` | `{}` | Request batch stop. |
| `/api/export` | `p` | Build current approved archive. |
| `/api/legacy` | `{}` | Open the specialized Ekole application. |

The token field may be omitted if `REPLICATE_API_TOKEN` is set. Generation returns after starting a worker; poll `/api/status` for completion and then reload the inventory. A successful start does not mean that all images were generated. The handler accepts only a known engine, a token and 1–126 unique existing task IDs; it rejects a second active batch under a lock. Stop is cooperative between tasks, not an immediate cancellation guarantee for an in-flight provider call. The legacy route starts the separate Ékole atelier and refuses a second simultaneous legacy process.

Errors generally return a JSON `error` message and HTTP 400; unauthorized mutations return 403 and unknown routes 404. Do not use these local routes as a remote service, assume they are versioned public contracts, or publish session tokens.
