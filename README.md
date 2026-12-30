# Learning Journal — Virnara

Catatan perjalanan belajarku dalam memahami pemrograman dan pengembangan web. Berisi ringkasan konsep dari kode yang kupelajari, hasil eksperimen mengubah logika program, serta latihan kecil dari proyek yang sedang kukerjakan.

## Daftar Catatan Konsep
- **HTML & CSS**
  - [Cara Kerja CDN dan CSS Selector Dasar](html-css/cdn-dan-font.md)
- **Database & Backend**
  - [Schema Mapping dan Operator Cadangan (`||` & `??`)](database/schema-mapping-fallback.md)
  - [Operator `$inc` MongoDB dan Sinkronisasi Stok Dua Arah](database/mongodb-inc-two-way-sync.md)
  - [Perbedaan HTTP `GET`, `POST`, dan Objek `req.body` di Express.js](database/express-get-post.md)
  - [Memahami HTTP Status Code (`200`, `400`, `500`) di Express.js](database/http-status-error-handling.md)
  - [Menyajikan File Frontend dengan `express.static()` dan Perbedaan Lokal vs GitHub](database/express-static-files.md)
  - [Membaca Data JSON Masuk dengan Middleware `express.json()`](database/express-json-middleware.md)
  - [Perbedaan Output `SELECT` vs `INSERT`, `UPDATE`, dan `DELETE` di SQL](database/sql-select-vs-dml-output.md)
  - [HTTP Methods dan Sifat *Safe* vs *Idempotent*](database/http-methods-safe-idempotent.md)
- **JavaScript**
  - [Mengambil Data Server dengan `fetch`, `async/await`, dan `try...catch`](javascript/fetch-api-async.md)
  - [Menyaring Data dengan `.filter()`, `.includes()`, dan Operator `&&`](javascript/array-filter-dan-pencarian.md)
  - [Menjumlahkan Data Array dengan `.reduce()`](javascript/array-reduce-total.md)
  - [Percabangan Singkat dengan Ternary Operator (`? :`)](javascript/ternary-operator.md)
  - [Mencari Satu Data Spesifik dengan `.find()`](javascript/array-find.md)
  - [Mencegah Input Spasi Kosong dengan `.trim()`](javascript/string-trim-validation.md)
  - [Menggabungkan Method Array (*Method Chaining*: `.filter()` + `.reduce()`)](javascript/method-chaining.md)
  - [Mengubah Bentuk Data Array dengan `.map()`](javascript/array-map-transform.md)
  - [Mengubah Objek ke Teks JSON dengan `JSON.stringify()` dan `JSON.parse()`](javascript/json-stringify-parse.md)

## Eksperimen & Latihan Kecil
- [Latihan Schema Mapping](experiments/schema-mapping-practice.js)
- [Latihan Perhitungan Checkout & Stok](experiments/checkout-practice.js)
- [Latihan Filter Kategori & Stok](experiments/filter-practice.js)
- [Latihan Hitung Total Keranjang dengan Reduce](experiments/reduce-practice.js)
- [Latihan Kategori Produk dengan Ternary Operator](experiments/ternary-practice.js)
- [Latihan Pencarian Produk Unik dengan Find](experiments/find-practice.js)
- [Latihan Validasi Input Produk](experiments/validasi-produk-practice.js)
- [Latihan Validasi Edge Case & Optional Chaining](experiments/validasi-edge-case.js)
- [Latihan Method Chaining (Filter + Reduce)](experiments/chaining-practice.js)
- [Latihan Transformasi Data Keranjang dengan Map](experiments/map-practice.js)
