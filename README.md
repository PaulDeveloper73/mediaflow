# MediaFlow — All-in-One Media Toolkit (Browser Prototype)

A responsive, browser-only prototype inspired by the supplied landing-page reference and the MediaFlow product specification. Built with semantic HTML5, Tailwind CSS (CDN utilities), custom CSS, and vanilla JavaScript. No backend, PHP, React, build step, or database is required.

## Run locally

1. Extract the project folder.
2. Open `index.html` in a modern browser. For best results, serve the folder with any static server (for example, `python -m http.server 8000`) and visit `http://localhost:8000`.
3. Tailwind CDN and Google Fonts need an internet connection. The custom stylesheet contains the complete app styling, so the core layout remains usable without those remote assets.

## Included areas

- Public overview landing page with hero converter panel, feature cards, how-it-works, optional support section, testimonial, responsive navigation and footer.
- Workspace overview, YouTube tools, Image Studio, Audio Studio, Video Studio, Document Studio, Creator Tools and AI Tools.
- My Workspace, Processing History, Favorites, Help & Guides, Contact, voluntary Support, Account and a demo Admin area.
- Responsive app sidebar, active navigation, mobile drawer, global search, theme toggle, notification panel and profile menu.
- Local demo-data CRUD for projects, files, jobs, favorites, users, support messages, FAQs, announcements and tool settings.
- Search, status filters, sorting and pagination on data tables; form validation, confirmation dialogs and toast feedback.
- Browser-native image adjustments, resize, format export and download; audio preview and supported WAV segment export; video metadata and frame capture; image-to-PDF via the browser print dialog; creator canvas export.
- Data stored in `localStorage`; uploaded file blobs are stored in IndexedDB so the browser's local-storage quota is not consumed by media files.

## Demo admin access

Open **Admin Login** and use:

- Email: `admin@mediaflow.local`
- Password: `MediaFlowDemo2026!`

This is a front-end demonstration gate only. It is not secure authentication and must not be used for a public deployment.

## Important processing and security limitations

This project is intentionally a front-end prototype. It does **not** download arbitrary YouTube videos, bypass DRM or access restrictions, or claim eligibility for content the user is not authorized to process. The YouTube area validates links and directs users to upload permitted source media when the platform route is unavailable.

The image tools perform actual browser Canvas operations (not AI enhancement). Audio preview and WAV segment export use browser media APIs where supported. Full video transcoding, PDF merge/split/OCR, AI transcription, AI enhancement, background removal, cloud jobs, secure multi-user storage, payment processing, rate limiting and server-side authorization require real processing engines/providers and a backend. These are visibly marked as not configured rather than simulated as completed work.

Admin access, user records, audit entries and all data are stored in the current browser profile. Local Storage and IndexedDB are not a substitute for server-side authentication, authorization, backups, or private file storage.

## Files

- `index.html` — app entry point.
- `styles.css` — responsive design system and components.
- `app.js` — routing, state, persistence, rendering and browser-native tools.

## Reset demo data

Use **Account → Reset local demo data**, or run `localStorage.removeItem('mediaflow_v1')` in the browser console and refresh. Uploaded media blobs can be cleared from the browser's IndexedDB site storage settings.

## Pre-delivery checks

- `app.js` passes the JavaScript parser (`node --check`).
- All 26 application route templates were rendered in a smoke harness without a template exception.
- All 71 rendered `data-action` controls have a corresponding delegated action handler; the form IDs have submit handlers.
- `styles.css` was parsed with no CSS syntax errors, and the entry HTML contains the expected app root and script references.
- A full interactive browser-session test was not completed in the build environment. Run the project in Chrome/Edge/Firefox and verify the actual device/browser media codec support before deployment.
