# Sakira Supply PWA

Progressive Web App (PWA) untuk **Database Surat Jalan & Purchase Order** milik **CV. Sakira Supply Solution**, terhubung langsung dengan backend Google Apps Script & Google Sheets.

## Fitur Utama

- **Daftar PO**: Pencarian, filter status (`On Proses` / `Terkirim`), filter pelanggan, tambah/edit/hapus PO, ubah status cepat dengan konfirmasi, dan **Export PDF PO (A4)**.
- **Surat Jalan (Delivery Note)**: Pilih No PO & No Surat Jalan, quick pills multi-SJ, auto-save packing (`G19`/`G20`), simpan perubahan ke sheet `Database` & `Surat Jalan`, **Export PDF A5 Landscape**, dan cetak langsung (`@media print` A5 landscape).
- **Pelanggan**: Manajemen daftar pelanggan, tipe customer, supplier, item/produk, alamat, dan kontak.
- **PWA & Offline Support**:
  - Dapat di-install di Android, iOS ("Add to Home Screen"), dan Desktop (Chrome/Edge).
  - Caching app shell melalui Service Worker (`sw.js`) dan cache data terakhir via `localStorage` sehingga tetap cepat dibuka dan bisa dibaca saat offline.

## Endpoint Backend (Google Apps Script)

Endpoint GAS yang terkonfigurasi di `index.html`:

```
https://script.google.com/macros/s/AKfycbwyz_JLhd2w1d_7HcAPZgPIyy1Dlq9-SB2J3lMVn_aZg5ZBoOPZ2T2VKD1ffs045Kqj/exec
```

> **Penting:** Pastikan deployment Web App di Google Apps Script disetel ke:
> - **Execute as:** Me
> - **Who has access:** Anyone

## Struktur File

- `index.html` — Aplikasi PWA utama (UI Tailwind CSS + client API GAS + cache offline)
- `manifest.webmanifest` — Web App Manifest PWA
- `sw.js` — Service Worker untuk offline app shell
- `icons/` — Ikon PWA (`favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`)
- `gas/Code.gs` — Salinan referensi script backend Google Apps Script
- `.nojekyll` — Nonaktifkan pemrosesan Jekyll di GitHub Pages

## Deploy ke GitHub Pages

1. Push repository ke GitHub (`safuanleo12/sakira-supply-pwa`, branch `main`).
2. Buka **Settings → Pages** di repository GitHub.
3. Pada **Source**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu klik **Save**.
4. Aplikasi dapat diakses di `https://safuanleo12.github.io/sakira-supply-pwa/`.
