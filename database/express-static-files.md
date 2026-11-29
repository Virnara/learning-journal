# Menyajikan File Frontend dengan `express.static()` dan Perbedaan Lokal vs GitHub

## Apa yang aku pelajari?
- Di Express.js, baris `app.use(express.static("public"))` berfungsi menunjuk folder `public/` sebagai tempat file tampilan (`index.html`, CSS, gambar) yang langsung dikirim ke browser pengguna.
- Struktur folder `public/index.html` harus tetap dipertahankan saat diunggah ke GitHub agar jalur pembacaan Express di `server.js` tidak rusak.
- GitHub hanya berfungsi sebagai tempat penyimpanan kode sumber (*repository*), bukan mesin untuk menyalakan server Node.js atau database MongoDB.
- Aplikasi full-stack tetap berjalan secara lokal di laptop (`http://localhost:3000`) saat `node server.js` dan layanan MongoDB diaktifkan, dan bisa diakses dari HP selama terhubung ke jaringan Wi-Fi atau hotspot yang sama lewat alamat IPv4 laptop.
