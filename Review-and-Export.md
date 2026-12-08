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

## Référence propriétaire — snapshot du 7 décembre 2026

Ékole avatar workflow; verify rights and review before activation.

### Le principe

Le fermier validé comme **direction artistique** est inclus dans `assets/style-ekole-fermier.png`.
Au premier chargement du catalogue Personnages, Atelier Images prépare automatiquement
`donnees/personnages/references/style.jpg` si ce fichier n’existe pas.
Il ne remplace **jamais** une référence de style déjà importée.

Le fermier n’est qu’une **référence de technique** (contours, volumes, rendu),
pas une identité à copier pour le photographe ou la sorcière. Le prompt le précise.

### Chemin de production

1. Charger les personnages : style global chargé automatiquement, sans coller de fichier.
2. Sélectionner les portraits neutres, choisir Replicate et lancer un lot payé.
3. Examiner les candidats découpés localement (`donnees/personnages/candidats`).
4. Approuver **un portrait neutre** : son image maître est enregistrée automatiquement.
   Les sept autres poses de ce personnage sont sélectionnées automatiquement.
5. Lancer le lot de poses : Atelier transmet automatiquement **deux références** au
   générateur (identité du personnage + style global), puis effectue le détourage.
6. Vérifier et publier les PNG : Atelier les copie et met à jour le catalogue
   d’Ékole Québec, avec sauvegarde avant remplacement.

Les validations humaines évitent de publier des visages ou costumes incohérents.
Aucune image ne doit être copiée/collée manuellement entre DALL·E, Replicate,
Atelier Images et Ékole Québec. Seul un jeton API Replicate valide est nécessaire
pour la génération payante. Ni Replicate ni Bria n’ont été testés en direct dans ce pack.

Source du dépôt : `compat/ekole/WORKFLOW_AVATARS_SANS_COPIER_COLLER.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
