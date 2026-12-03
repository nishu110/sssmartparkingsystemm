# ParkEase — Pure HTML, CSS & JavaScript Edition

A 100% static, zero-backend **Smart Parking Slot Booking & Management System** built strictly with **HTML, CSS, and Vanilla JavaScript** (`localStorage` persistence + live cross-tab sync).

## Files
```text
├── index.html          # Driver Booking Portal, Fee Calculator & Digital Pass Modal
├── admin.html          # Gatekeeper Terminal, Maintenance Grid, CSV Export & Audit Log
├── css/
│   └── style.css       # Responsive + Print-ready Digital Pass styles
└── js/
    ├── store.js        # LocalStorage state, pricing, promo & gatekeeper logic
    ├── qr.js           # Deterministic SVG QR code generator & formatting helpers
    ├── app.js          # Driver booking portal logic
    └── admin.js        # Gatekeeper & Admin dashboard logic
```

## How to Use
- **Open Locally:** Double-click `index.html` in any browser.
- **Deploy to Vercel / Netlify / GitHub Pages:** Upload this folder directly (no build step, no backend, no framework preset needed — `index.html` is at the root).
