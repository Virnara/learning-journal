# Perbedaan Output `SELECT` vs `INSERT`, `UPDATE`, dan `DELETE` di SQL

## Apa yang aku pelajari?
- **`SELECT`** menghasilkan *result set* berbentuk tabel (baris dan kolom) karena tujuannya membaca data dari database.
- **`INSERT`, `UPDATE`, dan `DELETE`** tidak mengembalikan tabel data secara bawaan, melainkan hanya status keberhasilan dan jumlah baris yang terpengaruh (*affected rows*).
- Di PostgreSQL, klausa **`RETURNING`** bisa ditambahkan di akhir `INSERT`, `UPDATE`, atau `DELETE` jika kita langsung butuh melihat data baris yang baru berubah (di SQL Server memakai `OUTPUT`).

## Contoh Query (PostgreSQL — Tabel `donatur`)
```sql
-- 1. SELECT: mengembalikan result set (tabel hasil)
SELECT username, fullname, email FROM donatur;

-- 2. INSERT: mengembalikan status & jumlah baris masuk (misal: INSERT 0 1)
INSERT INTO donatur (username, fullname, email)
VALUES ('budi', 'Budi Santoso', 'budi@example.com');

-- 3. UPDATE dengan RETURNING: mengembalikan baris yang baru diperbarui
UPDATE donatur
SET email = 'budi.baru@example.com'
WHERE username = 'budi'
RETURNING username, email;

-- 4. DELETE: mengembalikan status & jumlah baris terhapus (misal: DELETE 1)
DELETE FROM donatur
WHERE username = 'budi';
```

## Ringkasan Cepat
- Butuh membaca isi baris (misalnya saat di-loop dengan `ResultSet` di JDBC)? Gunakan **`SELECT`** (atau tambahkan **`RETURNING`** pada query perubahan data).
- Butuh memastikan berapa baris yang berhasil ditambah, diubah, atau dihapus? Cek jumlah *affected rows* dari **`INSERT`**, **`UPDATE`**, atau **`DELETE`**.
