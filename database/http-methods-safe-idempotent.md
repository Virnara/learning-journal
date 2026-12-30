# HTTP Methods dan Sifat *Safe* vs *Idempotent*

## Apa yang aku pelajari?
- **Safe:** Permintaan hanya membaca data dan tidak mengubah isi atau status di server (contoh: `GET`, `HEAD`, `OPTIONS`, `TRACE`).
- **Idempotent:** Mengirim permintaan yang sama persis berkali-kali menghasilkan **kondisi akhir server yang sama** seperti mengirimnya sekali. Semua method yang *safe* otomatis bersifat *idempotent*.
- **`POST`** tidak *safe* dan tidak *idempotent* karena mengirimnya dua kali bisa membuat dua data duplikat (misalnya dua transaksi *checkout* atau dua data donatur baru).
- **`PUT` vs `PATCH`:** `PUT` mengganti seluruh isi resource dan bersifat *idempotent*, sedangkan `PATCH` hanya mengubah sebagian field dan tidak selalu *idempotent* (tergantung logika di server).

## Ringkasan Method Utama
| Method | Fungsi Utama | Safe | Idempotent |
| :--- | :--- | :---: | :---: |
| `GET` | Membaca / mengambil data | Ya | Ya |
| `POST` | Membuat data baru / memproses aksi | Tidak | Tidak |
| `PUT` | Mengganti seluruh data pada resource | Tidak | Ya |
| `PATCH` | Memperbarui sebagian field data | Tidak | Tidak selalu |
| `DELETE` | Menghapus data | Tidak | Ya |
| `HEAD` / `OPTIONS` | Cek header / opsi komunikasi tanpa body | Ya | Ya |

## Alur Singkat Request ke Database
1. **Client (Browser / API tool)** mengirim HTTP Request (method + URL + header + body opsional).
2. **Routing Server** (Express.js atau Spring Boot) mencocokkan method dan URL ke fungsi handler/controller.
3. **Database** menjalankan query SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) atau MongoDB.
4. **Server** mengirim HTTP Response (status code `200`/`400`/`500` + header + body JSON/HTML).

## Contoh Penerapan
```text
GET    /api/donatur        -> Ambil daftar donatur (aman diulang)
POST   /api/donatur        -> Tambah donatur baru (jangan asal kirim ulang)
PUT    /api/donatur/12     -> Ganti seluruh profil donatur id 12
PATCH  /api/donatur/12     -> Ubah email saja pada donatur id 12
DELETE /api/donatur/12     -> Hapus donatur id 12 (hasil akhir di DB tetap terhapus)
```
