<p align="center">
  <a href="https://phwyverysad.github.io/uploadshare/">
    <img src="assets/preview.png" alt="UploadShare — upload and share files with a link and QR code" width="680">
  </a>
</p>

# UploadShare

A lightweight, browser-based file sharing tool. Pick a file (or drag and drop
it), upload it, and instantly get a **download link + QR code** to share with
anyone — no account or sign-up required.

## Features

- **Drag & drop or click to upload** — with file name and size preview before uploading
- **Live progress bar** with percentage and a cancel button mid-upload
- **Instant share link** with one-click copy to clipboard
- **Downloadable QR code** — scan to open the file link on another device
- **Upload history** — every upload on this device is saved locally (via
  `localStorage`) and can be re-opened, copied, or cleared at any time
- **No backend required** — uploads go directly from the browser to the
  [GoFile](https://gofile.io) API

## How it works

1. The page asks the GoFile API for an upload server
   (`GET https://api.gofile.io/servers`).
2. The file is uploaded straight to that server
   (`POST https://{server}.gofile.io/contents/uploadfile`) using
   `XMLHttpRequest`, so real upload progress can be shown.
3. On success, the returned download link is displayed together with a
   generated QR code, and the entry is stored in the local upload history.

## Tech stack

- **HTML / CSS / vanilla JavaScript** — no build step, no framework
- **Tailwind CSS** (CDN) + **Font Awesome** for the UI
- **QRCode.js** for QR code generation
- **GoFile API** for file hosting

## Project structure

| File | Description |
| --- | --- |
| `index.html` | Page markup: drop zone, upload progress, result/QR panel, history modal |
| `script.js` | Upload flow, GoFile API calls, QR generation, history (localStorage) |
| `style.css` | Custom styles and animations |

## Run locally

It's a fully static site — just serve the folder with any static server:

```bash
git clone https://github.com/phwyverysad/uploadshare.git
cd uploadshare
npx serve .
```

Then open the URL printed in your terminal (e.g. `http://localhost:3000`).

## Deployment

The site is deployed on **Vercel** as a static site — no build command or
configuration needed; just point Vercel at this repository (or drop the files
in any static host such as GitHub Pages, Netlify, or Cloudflare Pages).

## Notes

- Upload history is stored **only in your browser** (`localStorage` key
  `gofile_history`) — it is not synced across devices.
- File size limits and retention are governed by GoFile's policies.
- Because uploads go directly to GoFile, an internet connection is required.

## Author

Made by [@phwyverysad](https://github.com/phwyverysad)
