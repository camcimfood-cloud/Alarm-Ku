# JadwalKu & Target — Paket Siap GitHub Pages & Pembungkusan APK

Berkas di dalam paket ini sudah disesuaikan agar langsung cocok diunggah ke repositori GitHub Pages (`index.html` sebagai halaman utama) dan dibungkus menjadi aplikasi Android (misalnya lewat PWABuilder atau WebView/Capacitor).

## Isi Paket
1. `index.html` — Aplikasi utama mandiri (terhubung ke `./manifest.json` dan mendaftarkan `./sw.js` saat di-host lewat HTTP/HTTPS).
2. `manifest.json` — Konfigurasi Web App Manifest dengan `"start_url": "./index.html"` dan `"scope": "./"`.
3. `sw.js` — Service Worker untuk cache aset statis saat di-host di GitHub Pages.
4. `README.md` — Panduan singkat penggunaan & upload ke GitHub Pages.

## Cara Menggunakan
1. Ekstrak seluruh isi file `.zip` ke folder repositori atau folder lokal Anda.
2. Untuk uji lokal cepat, buka `index.html` di browser, klik **Aktifkan Suara**, lalu klik **Tes Suara Kegiatan**.
3. Untuk menjadikan APK dari link GitHub Pages:
   - Unggah `index.html`, `manifest.json`, dan `sw.js` ke repositori GitHub dan aktifkan **GitHub Pages**.
   - Masukkan URL GitHub Pages (`https://<username>.github.io/<repo>/`) ke alat pembungkus APK pilihan Anda (seperti PWABuilder atau proyek Android WebView/Capacitor).
