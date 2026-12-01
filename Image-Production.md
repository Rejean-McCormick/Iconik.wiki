# Image Production

Iconik supports two production paths: import a local image or generate a new candidate with a remote provider. Both paths pass through the same local normalization and version storage.

## Import existing images

1. Open a concept card and choose an authorized image file.
2. Optionally enable **Remove background** before uploading.
3. Inspect the normalized preview and select a version for review.

The upload limit is 16 MiB of decoded image bytes and 25 million pixels. The HTTP JSON body limit is 24 MiB, including base64 overhead. Unsupported or corrupted image files fail during decoding.

## Generate candidates

| UI engine | Engine ID |
| --- | --- |
| FLUX.2 Klein 4B | `replicate-klein-4b` |
| FLUX.2 Klein 9B | `replicate-klein-9b` |
| FLUX.2 Pro | `replicate-pro` |

Enter a Replicate token in the password field or set `REPLICATE_API_TOKEN` before starting the server. The application does not intentionally persist the token in project files. Do not put tokens into catalogs, prompts, commits or screenshots.

For a temporary PowerShell session:

```powershell
$env:REPLICATE_API_TOKEN = Read-Host 'Replicate API token'
py -3 -m iconik.server
# After the server stops:
Remove-Item Env:REPLICATE_API_TOKEN
```

The prompt includes concept label, context, composition (or label as fallback) and project style. A single optional style-reference image can accompany the batch. Check that you are authorized to send the reference and prompt content to Replicate. AI generation needs a network connection and may incur provider charges.

Select concepts individually or use **Select 10 missing images**. Search and filters help find candidates. Click **Generate selected** and confirm the potentially billable requests. One batch runs at a time, with 1–126 unique concept IDs; generation is sequential. **Stop** requests a stop between items, not immediate cancellation of an in-flight provider call. An error ends the batch; successful earlier items remain stored.

## Normalization

Images are decoded with Pillow, EXIF orientation is applied, and the result is converted to RGBA. The image is fitted proportionally into a square transparent canvas at the project size and saved as WebP (quality 85). Small inputs are not necessarily enlarged. Existing white backgrounds remain white unless removed.

Optional background removal:

```powershell
py -3 -m pip install 'rembg[cpu]'
```

Enable the checkbox before import or generation. The first invocation may download model files. Inspect fine details and edges before approval.

Next: [Review and Export](Review-and-Export).
