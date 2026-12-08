# Operations and Troubleshooting

## Snapshot verification — 2026-12-08

`python -m unittest discover -s tests -v` passed both supplied core tests in an isolated Linux copy; `node --check web/app.js` passed. No provider was invoked, and no receiving Konstellation checkout or private catalog was tested. The fixtures check only the documented local core behavior.

## Back up and update

Close the application before copying data. Back up the entire `workspace/` directory, specialized Ekole data and reference images, and any approved export required for downstream use. Keep credentials out of Git. The repository ignores `workspace/`, `.env`, Python caches and compiled Python files; do not rely on ignore rules to protect all other local data or exports.

Update the application files in the repository, preserving local workspace and domain data. Inspect any connector patch changes before reapplying them. To restore, close the server, keep a copy of the current workspace and restore the chosen backup. Verify project catalogs, approvals and representative exports before further production.

## Common issues

| Symptom | Action |
| --- | --- |
| Browser does not open | Copy the loopback URL printed in the terminal. Check that the server is still running. |
| Python/Pillow missing | Install Python 3.10+ and run `py -3 -m pip install -r requirements.txt` on Windows. |
| Catalog rejected | Check UTF-8, required headers, duplicate IDs, valid identifiers and unchanged existing source references. |
| Provider request fails | Check token, network, provider availability and account limits. A failed batch can leave earlier versions intact. |
| Background removal unavailable | Install `rembg[cpu]` into the same Python environment. |
| Stop does not take effect instantly | The running provider request must finish or fail before the next item is skipped. |
| No approved images | Approve a version before generating a new ZIP. Do not distribute a stale ZIP. |
| Symbols missing in receiver | Verify complete extraction, actual source reference/digest, SHA-256, local profile and configured path. |
| Patch hash mismatch | Do not force the patch; compare with the target revision and adapt/test it. |

## Verification

From the Iconik application root:

```powershell
py -3 -m unittest discover -s tests -v
node --check web/app.js
```

Node.js is only needed for the JavaScript syntax check and target integration tooling, not the core server. The two supplied Python tests exercise catalog bootstrap, import, normalization, approval, export, and invalid project identifiers. They do not qualify remote provider calls, real target deployments, receiver contracts or all security properties.

For a release or integration review, additionally test a small authorized catalog, multiple versions, revocation and export replacement, malformed manifests, modified images and mismatched source revisions. Verify real target builds and browser rendering separately. Record the actual revisions and commands used; do not claim qualification from fixture results alone.

## Reporting issues

Use the [repository issue tracker](https://github.com/Rejean-McCormick/Iconik/issues). Include the application revision, operating system, Python version, steps, expected/actual behavior and redacted error output. Do not attach tokens, private catalogs or sensitive images.
