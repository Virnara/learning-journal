# Membaca Data JSON Masuk dengan Middleware `express.json()`

## Apa yang aku pelajari?
- Secara bawaan, Express.js belum otomatis menerjemahkan paket data berformat JSON yang dikirimkan frontend lewat metode `POST`.
- Baris `app.use(express.json())` berfungsi sebagai *middleware* (perantara) yang membaca isi kiriman JSON dari frontend dan menyimpannya ke dalam objek `req.body`.
- Tanpa baris `app.use(express.json())` di bagian atas `server.js`, nilai `req.body` akan terbaca sebagai `undefined` sehingga proses *checkout* atau tambah produk langsung gagal.

## Contoh Kode (`PusatMart` - `server.js`)
```javascript
const express = require("express");
const app = express();

// Wajib dipasang sebelum rute app.post() agar req.body bisa dibaca
app.use(express.json());

app.post("/api/checkout", async (req, res) => {
  const { nama_pembeli, items } = req.body;
  res.json({ sukses: true, pembeli: nama_pembeli });
});
