# Mengubah Objek ke Teks JSON dengan `JSON.stringify()` dan `JSON.parse()`

## Apa yang aku pelajari?
- Pengiriman data lewat jaringan HTTP antara frontend dan backend hanya bisa membawa format teks (*string*), bukan objek JavaScript mentah.
- `JSON.stringify()` mengubah objek atau array JavaScript menjadi teks berformat JSON sebelum dikirim lewat `fetch` (`POST`) atau disimpan sebagai file cadangan.
- `JSON.parse()` melakukan proses sebaliknya: mengubah teks JSON kembali menjadi objek JavaScript agar propertinya bisa dibaca dan diolah kode.

## Contoh Kode
```javascript
const pesanan = { nama_pembeli: "Radel", total: 135000 };

// 1. Objek diubah menjadi teks JSON sebelum dikirim ke server
const paketKirim = JSON.stringify(pesanan);

// 2. Teks JSON dikembalikan menjadi objek agar bisa diakses propertinya
const dataObjek = JSON.parse(paketKirim);
console.log(dataObjek.nama_pembeli); // Hasil: Radel
