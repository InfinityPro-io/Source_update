# Fish Audio Studio

A Gradio web app for Fish Audio **S3 Pro** text-to-speech, inline emotion tags, and instant zero-shot voice cloning.

## Run locally

Use Python 3.11.9 or later, then install dependencies and start the app:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export FISH_API_KEY="your-fish-audio-api-key"  # Windows PowerShell: $env:FISH_API_KEY="your-fish-audio-api-key"
python app.py

---

### Push to Trigger Render Auto-Update

Once you replace the files locally, commit and push them to your GitHub branch:

```bash
git add requirements.txt app.py render.yaml README.md .github/workflows/auto-update-render.yml
git commit -m "Update to Fish Audio SDK 1.14 / S3 Pro and enable Render auto-updates"
git push
