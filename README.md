# Sakira Supply PWA (GitHub Pages)

Wrapper PWA ringan untuk aplikasi **Database Surat Jalan, PO, Pelanggan & Piutang — CV. Sakira Supply Solution** yang terhubung langsung ke link deployment Google Apps Script Anda.

## Keunggulan Auto-Update
- `index.html` memuat langsung link deployment Google Apps Script Anda (`?_v=<timestamp>`) tanpa di-cache oleh Service Worker (`sw.js`).
- Setiap kali Anda mengubah `Code.gs` atau `Index.html` di Google Apps Script lalu melakukan **Deploy → Manage deployments → Edit → New version → Deploy** (menggunakan deployment ID yang sama), aplikasi PWA di HP & desktop **otomatis menampilkan versi terbaru** tanpa perlu upload ulang ke GitHub.

## Cara Upload ke GitHub Pages
1. Ekstrak file `sakira-supply-pwa-github.zip`.
2. Buat repository baru (Public) di GitHub, misalnya `sakira-supply-pwa`.
3. Upload seluruh isi folder hasil ekstrak (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, `README.md`, dan folder `icons/`) ke root repository (branch `main`).
4. Buka menu **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → klik **Save**.
5. Tunggu 1–2 menit hingga muncul URL GitHub Pages Anda (`https://<username>.github.io/sakira-supply-pwa/`).
6. Buka URL tersebut di Chrome (Android) atau Safari (iPhone) lalu pilih **Install App / Tambahkan ke Layar Utama**.

## Catatan Penting Google Apps Script
- Pastikan pengaturan Web App deployment Apps Script Anda menggunakan:
  - **Execute as**: `Me`
  - **Who has access**: `Anyone` (agar tidak terhambat login Google di dalam iframe PWA).
- Jika suatu saat Anda membuat **New deployment** (URL `/exec` baru), cukup ganti variabel `GAS_WEBAPP_URL` di `index.html`.
