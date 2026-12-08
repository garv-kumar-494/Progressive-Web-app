# REKUT Studio — PWA

Static site (no server). Folder structure:

```
rekut-studio/
├── index.html        ← website + install popup + SW register
├── manifest.json     ← app name, colors, icons
├── sw.js             ← service worker (offline cache)
├── offline.html      ← offline fallback page
├── favicon.ico
└── icons/            ← 192/512 (any + maskable), apple-touch-icon, favicons
```

## Render par deploy
1. Poore folder ki saari files apne GitHub repo ke **root** me daalo (index.html root me hi honi chahiye).
2. Render → Static Site → Publish Directory: `.` (ya khali) → Build Command: khali.
3. Deploy ke baad https://rekut.onrender.com kholo.

## Test
- Android Chrome: page khulne ~4 sec baad upar "Install REKUT Studio" popup aayega.
- iPhone Safari: popup me "How to install" dabao (Share → Add to Home Screen).
- Desktop Chrome: address bar me install icon + upar popup.
- Chrome DevTools → Application → Manifest / Service Workers se check karo.

## Update karte waqt
Site me kuch change karo to `sw.js` me `VERSION = 'rekut-v1'` ko `'rekut-v2'` kar do, taaki users ko naya version mile.
