# One Rupee – One Dream | Full Website Prototype

This is a responsive, trilingual informational website and installable-PWA prototype.

## Quick start
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Use the language selector for English / Tamil / Hindi.
4. Open `admin.html` to view the demo-only admin dashboard.

For PWA install testing, run a local server from this folder:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`. PWA installation requires HTTPS or localhost and browser support.

## Exact folder structure
```text
OneRupeeOneDream_FullProject/
├── index.html
├── styles.css
├── app.js
├── pwa.js
├── manifest.webmanifest
├── service-worker.js
├── admin.html
├── README.md
├── PROJECT-PLAN.md
├── PRIVACY-NOTICE-DRAFT.md
├── TERMS-DRAFT.md
└── assets/
    ├── icon-192.svg
    └── icon-512.svg
```

## Important limits
- No payment gateway or contribution collection is present.
- No backend/database or real login is present.
- Admin page is a visual mock-up only and must not be exposed as a real secure admin portal.
- PWA is an installable web app on supported devices, not a native Android APK.
- All displayed figures are illustrative only.
- Do not accept money until qualified Indian legal and tax professionals review the model and a suitable payment provider approves it in writing.

See `PROJECT-PLAN.md`, `PRIVACY-NOTICE-DRAFT.md` and `TERMS-DRAFT.md`.
