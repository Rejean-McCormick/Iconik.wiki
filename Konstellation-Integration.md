# Konstellation Integration

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The local link is a navigation affordance, not evidence of identity federation, a deployed launcher, a route authorization or shared session. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** Iconik v0.2 shares a single approved symbol export between Konstellation Light and Full; activation is local and explicitly scoped. See [Approved Symbol Exports](Approved-Symbol-Exports). Dated evidence below retains its original scope.

Light and Full share the same Iconik project (`konstellation-light`) and approved export. The supplied catalog has 126 entries. Symbols are presentation sidecars, not Kristal graph assertions or modifications to canonical sources.

## Prepare the shared export

In Iconik, open **Konstellation · Light + Full**, review and approve the desired assets, then export. Extract the ZIP into a dedicated directory such as `C:\mycode\Iconik\exports\konstellation`. Replace that directory with every new export. The sidecar contains flat WebP files plus `manifest.json`.

## Light: local build integration

The patch is tied to exact target source hashes. From the Iconik application root, run the check first:

```powershell
py -3 connecteurs\konstellation\appliquer.py C:\mycode\Konstellation-Light
```

Only if the check passes, apply it:

```powershell
py -3 connecteurs\konstellation\appliquer.py C:\mycode\Konstellation-Light --apply
```

Use the actual local collection and export paths:

```powershell
Set-Location C:\mycode\Konstellation-Light
node scripts/preparer-site-web-126.mjs --collection "SOURCE_PATH" --local-only YES --symbols "C:\mycode\Iconik\exports\konstellation"
```

The patch adds `--symbols`, thumbnails and image integrity checks to the local preparation path. It retains the publication block for real collections. Inspect the local output; missing symbols retain normal rendering, and mismatched source revisions are rejected. Do not interpret a successful local build as permission to publish.

## Full: public Kristals reader (local profile)

Run the check and, only on success, apply:

```powershell
py -3 connecteurs\konstellation-complet\appliquer.py C:\mycode\Konstellation
py -3 connecteurs\konstellation-complet\appliquer.py C:\mycode\Konstellation --apply
```

In CMD, enable the sidecar and start the target application:

```bat
set "KONSTELLATION_ICONIK_SYMBOLS=C:\mycode\Iconik\exports\konstellation"
cd /d C:\mycode\Konstellation
call Konstellation.cmd
```

The public reader at `/kristals-publics/index.html` displays matching symbols near titles (96 px, 64 px on mobile). The integration is explicitly local-profile and loopback-only. It requires the existing public index and remote semantic bundles; this is not offline reading. Private views, Astrolabe, isolated v11 views and permissions are unchanged.

The Full receiver matches slug, source reference and surface digest. Missing/invalid sidecars fall back to normal rendering; invalid, tampered or missing image files are not advertised/served. Refresh after replacing the sidecar.

## Qualification and rollback

Both patch tools check source hashes before modifying files and keep backups. Do not bypass a mismatch; adapt and retest the patch against the actual checkout. Preserve the reported backups and restore them to roll back; for Full, remove only files listed in `created-files.json` and rebuild.

The Full connector guide reports 10 passing fixture-based tests on a snapshot copy; this is not evidence of real remote calls or production deployment. Verify the actual target build, local browser rendering, matching/mismatched revision cases and revocation before relying on the integration.
