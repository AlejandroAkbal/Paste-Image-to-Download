<p align="center">
  <img src=".github/art/icon.png" alt="Paste Image to Download icon" width="96" height="96" />
</p>

<h1 align="center">Paste Image to Download</h1>

<p align="center">
  <strong>Turn any image in your clipboard into a saved file with one shortcut.</strong><br />
  Live at <a href="https://paste.photos">paste.photos</a>. Press <code>Ctrl+V</code> or <code>Cmd+V</code> to download clipboard screenshots straight to disk locally, with zero uploads and offline PWA support.
</p>

<p align="center">
  <a href="https://paste.photos">
    <img src="https://img.shields.io/badge/live-paste.photos-D93870?logo=googlechrome&logoColor=white" alt="Open live app at paste.photos" />
  </a>
  <a href="#key-capabilities">
    <img src="https://img.shields.io/badge/PWA-offline%20ready-169B78" alt="Offline-ready Progressive Web App" />
  </a>
  <a href="#key-capabilities">
    <img src="https://img.shields.io/badge/privacy-zero%20uploads-181D2C" alt="Zero server uploads" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/AlejandroAkbal/Paste-Image-to-Download" alt="AGPL-3.0 License" />
  </a>
</p>

## How it works

<p align="center">
  <img
    src=".github/art/workflow-preview.png"
    alt="Three-step workflow for paste.photos showing copying an image, pressing Ctrl+V on paste.photos, and saving image.png directly to disk with zero bytes uploaded"
    width="800"
  />
</p>

Skip opening MS Paint, Preview, or an image editor just to save a clipboard screenshot. Open [paste.photos](https://paste.photos), paste, and the browser saves the image file immediately.

## Try it live

Open **[paste.photos](https://paste.photos)** in any desktop or mobile browser:

1. **Copy an image:** Take a screenshot to your clipboard or right-click and copy any image from a webpage or chat app.
2. **Paste or click:** Press `Ctrl+V` (Windows and Linux), `Cmd+V` (macOS), or click the large drop area on [paste.photos](https://paste.photos).
3. **File saved:** Your browser creates a local `Blob` URL (`URL.createObjectURL`), triggers an immediate file download, and revokes the URL right after.

## Key capabilities

- **100% client-side execution:** Clipboard image blobs stay on your machine. Nothing is sent over the network.
- **Two trigger modes:** Listens to the native `paste` keyboard event and also supports clicking the drop area via `navigator.clipboard.read()`.
- **Installable offline PWA:** Pre-caches static assets with a service worker so you can install [paste.photos](https://paste.photos) as a desktop or mobile app and use it without internet access.
- **Light, dark, and bilingual UI:** Includes a light/dark theme toggle and English and Spanish translations (`locales/en.yml`, `locales/es.yml`).

## Comparison with common alternatives

| Method | Paste Image to Download (`paste.photos`) | MS Paint / image editor | Cloud paste hosts (Imgur, etc.) |
| :--- | :--- | :--- | :--- |
| **Steps to save a clipboard image** | 1 shortcut (`Ctrl+V` or `Cmd+V`) | Open app, paste, Save As, pick folder | Paste, upload, right-click save |
| **Privacy** | 100% local in browser, zero uploads | Local | Uploads image to a remote server |
| **Works offline** | Yes (installable PWA) | Yes | No |
| **Cross-platform** | Any modern browser on Windows, macOS, Linux, mobile | OS-specific desktop app | Browser |
| **License** | AGPL-3.0 (self-hostable static build) | Proprietary or bundled | Proprietary |

## Self-hosting and development

Built with Vue 3, Vite (`vite-ssg`), UnoCSS, Vue I18n, and `vite-plugin-pwa`.

```bash
git clone https://github.com/AlejandroAkbal/Paste-Image-to-Download.git
cd Paste-Image-to-Download
pnpm install
```

Run the development server on `http://localhost:3333`:

```bash
pnpm dev
```

Build the static site to `dist/`:

```bash
pnpm build
pnpm preview
```

Run type checking and unit tests:

```bash
pnpm typecheck
pnpm test:unit
```

## Known limits

- The browser Clipboard API (`navigator.clipboard.read()`) requires a secure context (`HTTPS` or `localhost`).
- Clicking the paste button instead of pressing `Ctrl+V` or `Cmd+V` may prompt your browser to grant clipboard read permission once.
- Only clipboard entries with an `image/*` MIME type trigger a download; plain text and non-image items are ignored.

## Community

<a href="https://www.producthunt.com/posts/paste-image-to-download?utm_source=badge-featured&utm_medium=badge" target="_blank">
  <img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=364588&theme=dark" alt="Paste Image to Download featured on Product Hunt" width="250" height="54" />
</a>

## License

[AGPL-3.0](LICENSE)
