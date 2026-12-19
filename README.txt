AI by Prasanna — installable PWA bundle

IMPORTANT: A Progressive Web App must be served from HTTPS (or localhost) to be installable.
This ZIP is the complete website bundle; it is not an APK and cannot be installed directly by opening the ZIP.

Deploy using GitHub Pages (free option):
1. Create/sign in to GitHub.
2. Create a new public repository, e.g. ai-by-prasanna.
3. Upload ALL files and folders from this ZIP, keeping the folder structure.
4. In the repository: Settings -> Pages -> Deploy from a branch -> main -> /(root) -> Save.
5. Wait for GitHub Pages to publish the HTTPS website.
6. Open the published website URL in Chrome on Android.
7. Tap Chrome ⋮ -> Install app (or Add to Home screen).

AI setup:
- Open AI settings inside the app and provide a Gemini API key from https://aistudio.google.com/app/apikey.
- This starter keeps the key in browser memory only. It is still a client-side prototype; do not use a sensitive or production API key.
- API usage can have quotas or charges. Check Google's current terms and pricing.
- Chat history is currently kept only in the current page session.

Files:
index.html, manifest.webmanifest, sw.js, icons/
