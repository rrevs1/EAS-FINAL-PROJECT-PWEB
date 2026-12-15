# SIMATK

## Nama Usulan Proyek
SIMATK: Sistem Informasi Manajemen Inventaris Alat Tulis Kantor Berbasis Web

## Deskripsi Proyek
SIMATK adalah aplikasi web untuk mengelola persediaan ATK: barang, kategori, supplier, dan stok masuk/keluar. Aplikasi memantau stok secara real time, memberi peringatan stok menipis, merekomendasikan pembelian ulang, dan menampilkan grafik agar keputusan pengadaan lebih cepat dan akurat dibanding pencatatan manual.

Teknologi: HTML, CSS, Bootstrap 5, JavaScript (Chart.js), PHP Native (PDO), MySQL.

## Fitur
**Autentikasi dan peran**
- Login/logout dengan `password_hash()` dan `password_verify()`.
- Admin: CRUD barang, kategori, supplier, import CSV, kelola pengguna. Staf: melihat data, mencatat stok, melihat riwayat dan restock. Dicek di sisi server.

**Inventaris**
- CRUD barang, kategori, supplier, dengan validasi form (HTML, JavaScript, server).
- Upload foto barang (JPG/PNG/WEBP, maks 2 MB, dicek tipe aslinya, nama file diacak).
- Live search tanpa reload (kode, nama, kategori).
- Stok masuk/keluar; stok tidak bisa minus.

**Pemantauan**
- Peringatan stok menipis: banner di dashboard, lencana di menu, status di tabel barang.
- Riwayat/log transaksi dengan petugas, filter jenis dan tanggal.
- Rekomendasi restock otomatis: target = terbesar antara 2x stok minimum dan pemakaian 30 hari; saran = target - stok.
- Grafik: stok vs minimum, stok per kategori, pergerakan 7 hari.

**Data**
- Export CSV barang dan riwayat; import CSV barang (kode yang sudah ada diperbarui, stok ikut diganti dan tidak masuk log).

**Landing page**
- Halaman awal publik (`home.php`) sebelum login: hero, statistik, fitur, cara kerja, kondisi stok dari database, peran, dan tombol Masuk. Responsif dan beranimasi.

**Keamanan**: prepared statements, token CSRF, escape output, regenerasi sesi, validasi upload.

## Instalasi (XAMPP, PHP 8+, aktifkan ekstensi fileinfo)
1. Salin folder `atk` ke `htdocs`.
2. Jalankan Apache dan MySQL.
3. Import `database.sql` lewat phpMyAdmin (akan menghapus dan membuat ulang database `db_atk`).
4. Buka http://localhost/atk/ (landing page), lalu klik Masuk atau buka http://localhost/atk/login.php
5. Akun awal (dibuat otomatis): `admin` / `admin123` dan `staf` / `staf123`. Ganti setelah login.

Bootstrap, Chart.js, dan font dimuat dari CDN, jadi perlu internet. Koneksi database ada di `config.php`.

## Struktur
config.php, home.php (landing page), login.php, logout.php, index.php (dashboard), data.php (CRUD + live search), stok.php, riwayat.php, restock.php, users.php, io.php (import/export), assets/, uploads/, database.sql
