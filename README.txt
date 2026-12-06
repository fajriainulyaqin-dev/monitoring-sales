MONITORING SALES — PWA

Isi paket:
- index.html: aplikasi utama
- manifest.webmanifest: identitas PWA
- sw.js: service worker/cache dasar
- icons/: ikon aplikasi

CARA PAKAI:
1. Ekstrak ZIP.
2. Upload seluruh isi folder ke hosting HTTPS (misalnya GitHub Pages atau Vercel).
3. Buka alamat website dari Chrome Android.
4. Pilih menu browser > "Tambahkan ke layar utama" / "Install app".

CATATAN:
- PWA dan Service Worker memerlukan HTTPS (atau localhost); membuka index.html langsung dari file manager tidak akan mengaktifkan instalasi PWA.
- Data tersimpan di localStorage browser/perangkat dan origin website ini. Data dari versi file:// sebelumnya tidak otomatis pindah ke versi HTTPS/PWA.
- OCR memakai Tesseract.js dari CDN sehingga pembacaan foto memerlukan koneksi internet saat library belum tersedia.
