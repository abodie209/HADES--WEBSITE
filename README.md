# Hades Website

This project is a Vite + React + TypeScript app.

## Development
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```
The production build will be in `dist/`.

## Deploy to Vercel
- Framework preset: **Vite**
- Build Command: `vite build`
- Output Directory: `dist`
- Add SPA rewrite (already included in `vercel.json`):
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

## Customize
- **Title & Meta**: `index.html` (updated to "Hades").
- **Favicon**: `public/icon.png` and `public/favicon.ico` (replaced).
- **Assets**: `public/uploads/`.
