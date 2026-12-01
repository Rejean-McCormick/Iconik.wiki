# Review and Export

## Review workflow

Each concept has zero or more image versions and at most one approved version. The default preview is the approved version if one exists; otherwise it is the most recent candidate. Choose another entry in the version selector to compare images.

Review relevance, consistency, visual legibility, cropping, unwanted text, transparency, source revision and usage rights. Click **Approve** to select the displayed version, or **Revoke approval** to clear the selection. Generating or importing a new candidate does not automatically replace an approved version.

| Status | Meaning |
| --- | --- |
| No image | No candidate exists. |
| Needs review | Candidates exist; none is approved. |
| Approved | One version is selected for export. |

## Export

Click **Export approved images**. Iconik packages only the currently approved versions and verifies each image's SHA-256 against its record. The archive is written to `workspace/projects/<project-id>/exports/approved.zip`; the browser downloads a copy. A project with no approved images cannot create a new export.

The ZIP contains a flat list of `<concept-id>.webp` files and `manifest.json`. Example (illustrative digest and byte length, not a valid export):

```json
{
  "format": "iconik.assets/1.0",
  "project": "demo",
  "connector": "generic",
  "authority": "derived_non_authoritative",
  "created": "2026-12-01T12:00:00+00:00",
  "entries": [
    {
      "id": "music",
      "label": "Music",
      "source_ref": "",
      "surface_digest": "",
      "path": "music.webp",
      "sha256": "<actual SHA-256 hex digest>",
      "bytes": 1234,
      "review_status": "approved"
    }
  ]
}
```

Consumers should validate the format, connector, authority, identifiers, unique paths, review status, file lengths and actual file hashes, and match source identity and revision when applicable. Never treat the manifest as proof of copyright or semantic validity. Hashes detect byte changes; they do not provide a signature or prove authorship.

## Revocation and replacement

Revocation affects subsequent successful exports, not already downloaded ZIPs or extracted folders. If no approved images remain, export fails and a prior archive may still exist. Remove or retire outdated copies explicitly. Replace the receiving sidecar directory in full with the new export rather than merging files. Receivers and publishers remain responsible for removing previously distributed assets.

Next: [Integrations](Integrations).
