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
Open http://localhost:7860. By default, the app uses s3-pro-free (free under fair-use limits); switch to s3-pro or drama-3 if you have API credits.
Deploy & Auto-Update on Render CPU
Blueprint (Recommended)
1. Push this repository to GitHub.
2. In Render, choose New → Blueprint, select this repository, and apply render.yaml.
3. Optionally enter FISH_API_KEY when prompted (or leave blank to enter it in the UI).
4. autoDeployTrigger: commit ensures every push to your branch automatically rebuilds and updates your Render CPU service with the latest fish-audio-sdk.
Automatic Redeploys When Fish Audio Updates Its SDK
1. In Render, open your service's Settings → Deploy Hook and copy the webhook URL.
2. In your GitHub repo, go to Settings → Secrets and variables → Actions → New repository secret.
3. Create RENDER_DEPLOY_HOOK_URL with your Render Deploy Hook URL.
4. The .github/workflows/auto-update-render.yml workflow checks PyPI daily and automatically triggers a fresh Render CPU build whenever a new fish-audio-sdk version is released.
---

### Push to Trigger Render Auto-Update

Once you replace the files locally, commit and push them to your GitHub branch:

```bash
git add requirements.txt app.py render.yaml README.md .github/workflows/auto-update-render.yml
git commit -m "Update to Fish Audio SDK 1.14 / S3 Pro and enable Render auto-updates"
git push
Render will detect the commit immediately, install fish-audio-sdk>=1.14.0,<2025.0.0, and restart your CPU web service with the updated app.
