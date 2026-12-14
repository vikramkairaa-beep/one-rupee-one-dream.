# One Rupee – One Dream: Project blueprint

## What is included
- Responsive English/Tamil/Hindi informational website.
- Navigation, FAQ, project explanation and transparent planning status.
- PWA manifest and service worker for installable web-app behavior on supported browsers/HTTPS hosting.
- Admin dashboard visual mock-up with fictional zero values.
- Draft privacy notice and terms for professional review.

## What is not included
- Native Android APK.
- User registration or login.
- Backend API or production database.
- Real admin authentication.
- Payment gateway, QR code, bank details or contribution collection.
- Live contribution counter or real financial reporting.

These are intentionally excluded until the legal/business model is approved. A PWA can be installed on many Android devices from a supported browser, but it is not the same as a Play Store native Android app.

## Folder layout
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

## Run locally
For a quick preview, open `index.html` in a browser. Language switching and responsive layout work locally.
PWA installation/service worker requires HTTPS or localhost. For local PWA testing, use a local static server:
- Python: `python -m http.server 8000`
- Then open `http://localhost:8000`

## Before production
1. Define the lawful purpose and exact ownership/recipient of any funds.
2. Have an Indian lawyer and chartered accountant review the proposed structure, tax treatment, disclosures and applicable permissions.
3. Obtain written payment-provider approval for the exact use case.
4. Build secure backend, database, admin authentication and audit logging.
5. Complete privacy, security, grievance, refund and consumer-protection reviews.
6. Conduct independent security and accessibility testing.
7. Only then consider enabling payment collection.
