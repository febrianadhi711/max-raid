# Poke5e Max Raid (Owlbear Rodeo)

## Cara pasang
1. Upload folder ini ke hosting statis (GitHub Pages, Netlify, Cloudflare Pages, dll).
2. Di Owlbear Rodeo: Profil > Add Extension > isi URL ke `.../manifest.json`.
3. Tombol "Max Raid" muncul di toolbar. GM mengatur raid, pemain hanya melihat.

## Uji lokal
`npx serve .` lalu pakai `http://localhost:3000/manifest.json` (CORS harus aktif; `npx http-server --cors` juga bisa).

## Jika muncul "Failed to fetch"
- URL harus publik (https) dan langsung membuka isi `manifest.json` di browser.
- Server harus mengirim header `Access-Control-Allow-Origin: *`. GitHub Pages sudah otomatis; Netlify/Cloudflare Pages memakai file `_headers`, Vercel memakai `vercel.json` (sudah disertakan).
