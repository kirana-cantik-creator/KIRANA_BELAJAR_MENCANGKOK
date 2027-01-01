# Kirana Belajar Mencangkok 1.0 — oleh KIRANA CANTIK

## GitHub Pages
1. Buat repositori, unggah **isi** folder ini (index.html di akar).
2. Settings → Pages → Deploy from a branch → main / root.
3. Buka alamatnya sekali saat online, lalu aplikasi bisa dipakai offline. Di Android: menu Chrome → Instal aplikasi.

## Di komputer
`python -m http.server` di folder ini, buka http://localhost:8000

## APK (Capacitor)
    npm init -y
    npm i @capacitor/core @capacitor/cli @capacitor/android
    mkdir www && cp -r index.html offline.html manifest.json service-worker.js icons www/
    npx cap init "Kirana Belajar Mencangkok" com.kiranacantik.cangkok --web-dir www
    npx cap add android && npx cap open android
Di APK, ekspor berkas dan notifikasi perlu plugin Capacitor tambahan.

## Belum ada di versi 1.0
Kuis baru 15 soal (target 100), galeri foto, ilustrasi gambar khusus (masih emoji), animasi lucu tambahan, sinkronisasi/galeri online, pemisahan style.css/app.js/database.js.
