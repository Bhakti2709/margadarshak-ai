<p align="center"><img src="docs/cover.png" width="100%" alt="Margadarshak AI: fill official forms by voice in English, Hindi or Marathi"></p>

<p align="center"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA"></p>

# Margadarshak AI – AI Based Form Assistant

Voice-guided, multilingual (English, Hindi, Marathi) form filling with offline storage.

## Run locally
Voice APIs need http(s) or localhost, not file://.
    python3 -m http.server 8000     # then open http://localhost:8000
Use Chrome or Edge for speech recognition.

## Deploy (free)
- Netlify: drag this folder onto https://app.netlify.com/drop
- GitHub Pages: push the files to a repo, Settings > Pages > deploy from main branch
- Vercel: `npx vercel` inside this folder

## What works standalone
Voice and typed form filling, validation, three languages, My details, saved forms
(browser localStorage), offline use (service worker), installable as an app (manifest).

## What needs a backend (not included)
- Photo form scanning: add an endpoint that sends the image to a vision model or OCR service
  and returns JSON { title, fields:[{label,key,value,tip}] }; call it in the `#go` click handler in index.html.
- Cloud database and login: replace the `cput` function and the startup block that pulls data
  with calls to Firebase, Supabase or your own API.
These two features worked in the Claude-hosted version through Claude's built-in runtime.
