# Ekole and Encyk

## Ekole

The **Ekole · Québec and Pastorale** button opens the specialized educational workflows separately from the universal project gallery. The implementation is under `compat/ekole/` and includes existing domain-specific catalog, character, prompt and image-production functions.

These workflows retain their own data, repository paths, language and budget controls. The main Iconik interface is English; the specialized Ekole interface is not fully translated. Do not assume that generic Iconik projects share the specialized budget counter or write directly into Ekole catalogs.

Before using the specialized workflows, configure the actual local Ekole paths, preserve existing reference images and authorized domain data, and review the destination before injection or publication. Raster media may not be present in a source-only snapshot. Back up the specialized data separately from the main `workspace/` directory.

## Encyk

The default `encyk` project provides a starting point for concept-based visual work. Import a catalog, set compositions, create candidates, review and export approved assets using the Encyk connector.

The current Encyk connector uses the generic `iconik.assets/1.0` export format. A dedicated receiving contract, import automation and end-to-end validation are not established in the supplied implementation. Treat the ZIP as a handoff artifact, not evidence of successful ingestion.

Before automating an Encyk handoff, define source identity, revision matching, asset rights, manifest validation, approval scope, removal and publication responsibilities. Keep canonical entries separate from their visual assets.

## Référence propriétaire — snapshot du 7 décembre 2026

Ékole compatibility contract, distinct from native Iconik.

### Frontière

- **`libre` (défaut)** : 38 rôles × 8 poses, 304 illustrations indépendantes (`libre-*`). Pas de portrait maître requis. Aucun envoi de référence visuelle; revue humaine avant toute publication.
- **`maitres` (explicite)** : catalogue `ekole.personnages/4` de **3 040 ressources suivies**, 380 compagnons et 76 maîtres originaux, avec variantes et poses. Les références doivent être présentes et approuvées selon les règles du moteur.
- Le catalogue est lu depuis le dépôt frère `ekole-quebec`; **aucun fichier approuvé n'est régénéré ni publié** par cette mise à jour.

### Contrat HTTP (serveur local)

L'API utilise `mode=libre` si `mode` n'est pas fourni. Une requête d'édition d'identité suivie doit spécifier `mode=maitres`. Exemple local, sans réseau externe ni coût :

```json
{
  "root": "C:\\mycode\\Ekole\\ekole-quebec",
  "mode": "maitres",
  "id": "role-bucheron",
  "style": ""
}
```

Appliquer explicitement ce champ à `/api/personnages/prompt-editeur`, `/api/personnages/prompt-enregistrer` et `/api/personnages/prompt`. Les autres endpoints conservent leurs contrôles de sécurité et d'approbation. Il n'y a pas de rétrocompatibilité implicite confirmée pour les anciens clients qui omettent le mode.

Source du dépôt : `compat/ekole/CONTRAT_MODES_PERSONNAGES_2026-11-23.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
