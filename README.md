# AVSEC Shift Log

Aplikasi catatan shift dan serah terima Aviation Security. Berjalan offline di HP.

## Upload ke GitHub Pages
1. Buat repository baru di GitHub (mis. `avsec-shift-log`), lalu upload **semua isi folder ini**: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, **dan folder `icons`** (berisi 6 file PNG).
   - Folder `icons` wajib ikut. Tanpa ikon, Chrome tidak menampilkan opsi *Instal aplikasi*.
   - Cara termudah: ekstrak ZIP, buka repository → **Add file → Upload files**, lalu seret (drag) **semua isi folder termasuk folder `icons`** sekaligus.
2. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Tunggu sekitar 1 menit. Alamatnya: `https://NAMA-GITHUB.github.io/avsec-shift-log/`

## Pasang di HP
- **Android (Chrome):** buka alamat di atas, ketuk menu ⋮ → **Instal aplikasi**.
- **iPhone (Safari):** buka alamat di atas, ketuk **Bagikan** → **Tambahkan ke Layar Utama**.

Setelah terpasang dan dibuka sekali dengan internet, aplikasi bisa dipakai tanpa internet.

## Data
Semua data (termasuk histori 30 hari) tersimpan di penyimpanan browser HP. Jangan hapus data browser/situs, karena histori ikut terhapus. Gunakan **Salin cadangan (JSON)** di tab Serah secara berkala.

## Memperbarui aplikasi
Ganti `index.html` di GitHub, lalu naikkan angka `VERSION` di `sw.js` (mis. `v2` → `v3`). Buka aplikasi dengan internet, tutup, lalu buka lagi.
