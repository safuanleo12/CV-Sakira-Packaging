# PWA Database Surat Jalan & PO — CV. Sakira Supply Solution

Aplikasi Progressive Web App (PWA) yang terhubung langsung ke endpoint deploy Google Apps Script:
`https://script.google.com/macros/s/AKfycbwyz_JLhd2w1d_7HcAPZgPIyy1Dlq9-SB2J3lMVn_aZg5ZBoOPZ2T2VKD1ffs045Kqj/exec`

## Struktur File Repository
- `index.html` — Antarmuka aplikasi lengkap beserta *bridge* `fetch()` otomatis ke Web App Google Apps Script.
- `manifest.json` — Konfigurasi instalasi PWA (ikon aplikasi, nama, warna tema, mode *standalone*).
- `sw.js` — Service Worker dengan strategi **Network-First** agar setiap perubahan data maupun pembaruan deploy langsung otomatis aktif tanpa tertahan cache lama.
- `icons/` — Ikon aplikasi ukuran 180x180 (iOS), 192x192, dan 512x512 (Android/Desktop).

## Cara Deploy di GitHub Pages
1. Upload seluruh isi folder ini (`index.html`, `manifest.json`, `sw.js`, dan folder `icons/`) ke root repository GitHub Anda.
2. Buka **Settings** > **Pages** di repository GitHub.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch** (`main` / `/root`), lalu klik **Save**.
4. Buka URL GitHub Pages Anda di Chrome (Android/Desktop) atau Safari (iOS), lalu pilih **Install App / Tambahkan ke Layar Utama**.

## Catatan Penting pada Google Apps Script
Pastikan pengaturan **Deploy > Manage deployments** pada Google Apps Script Anda menggunakan:
- **Execute as:** `Me`
- **Who has access:** `Anyone`
