# Getting Started

## Requirements

- Python 3.10 or later and a modern web browser.
- Pillow 10 or later (installed from `requirements.txt`).
- Git, if cloning the repository or updating from GitHub.
- Internet access and a Replicate account/token only for AI generation. Optional background removal requires `rembg[cpu]` and may download a model on its first use.

## Windows installation

Clone only if you do not already have a checkout:

```powershell
cd C:\mycode\Iconik
git clone https://github.com/Rejean-McCormick/Iconik.git
```

For the existing checkout at `C:\mycode\Iconik\Iconik`:

```powershell
Set-Location C:\mycode\Iconik\Iconik
py -3 -m pip install -r requirements.txt
.\LANCER_ICONIK.cmd
```

The launcher starts the Python server and opens the browser. Alternatively run `py -3 -m iconik.server`. The terminal prints the loopback URL and dynamically selected port. Keep the terminal open while working.

## Linux and macOS

```bash
git clone https://github.com/Rejean-McCormick/Iconik.git
cd Iconik
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 -m iconik.server
```

The core server is Python-based; specialized workflows and Windows launchers may require platform-specific setup.

## First session

1. Open **Konstellation · Light + Full** to explore the supplied 126 concepts, or create your own project from **New project**.
2. Import a catalog if needed. Edit a concept's composition and leave the field to save it.
3. Upload an authorized image using the concept card's file control, or select concepts and generate images with a Replicate token.
4. Choose a version and click **Approve**.
5. Click **Export approved images** to download the ZIP.

No provider token is required for the upload/review/export workflow. Start with a small test before launching a paid batch.

## Stop the server

Press `Ctrl+C` in its terminal. Stopping the process during generation may interrupt a local operation; a provider request already submitted may still be billed.

Next: [Projects and Catalogs](Projects-and-Catalogs).
