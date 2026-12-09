# Laporan Perencanaan Proyek

## Ujian Praktik Pemrograman Web Berbasis Project

**SIMATK: Sistem Informasi Manajemen Inventaris Alat Tulis Kantor Berbasis Web**

Tanggal pengumpulan: 9 Desember 2026

## Identitas Tim

| | |
|---|---|
| Nama tim | Nama Timnya Apa |
| Mata kuliah | Pemrograman Web |
| Pilihan soal | No. 1, Inventory Management |
| Nama aplikasi | SIMATK |

Anggota tim:

| No | Nama | NIM |
|---|---|---|
| 1 | Sanchia Revana Koasasi | 5025251060 | 
| 2 | Mas Ayu Lana Afiah | 5025251064 | 

## 1. Nama Aplikasi

Nama aplikasi: **SIMATK**

SIMATK adalah aplikasi web untuk mengelola persediaan alat tulis kantor (ATK): data barang, kategori, supplier, dan stok. Nama ini dipilih karena pendek, mudah diingat, dan langsung menggambarkan fungsi aplikasinya, yaitu menyimpan dan memantau stok barang.

## 2. Deskripsi Aplikasi

Banyak toko alat tulis (ATK) kecil, terutama yang berada di sekitar kampus dan sekolah, masih mencatat stok barang di buku tulis atau spreadsheet. Cara ini sering menimbulkan masalah: jumlah stok di catatan berbeda dengan stok di rak, riwayat barang masuk dan keluar sulit ditelusuri, dan pemilik baru sadar sebuah barang habis setelah ada pembeli yang menanyakannya.

SIMATK dibuat untuk mengatasi masalah tersebut. Aplikasi ini mengelola data barang, kategori, dan supplier dalam satu tempat, mencatat setiap perubahan stok sebagai transaksi, dan menampilkan ringkasan kondisi stok lewat dashboard dan grafik. Barang yang hampir habis ditandai otomatis, dan sistem memberi daftar rekomendasi barang yang perlu dibeli lagi beserta supplier-nya.

Pengguna aplikasi terbagi menjadi dua peran. Admin (pemilik toko) bisa mengelola seluruh data, termasuk menghapus data dan mengatur akun pengguna. Staf hanya bisa mencatat stok masuk dan keluar serta melihat data. Pembagian ini menjaga data tetap aman dari perubahan yang tidak disengaja.

Aplikasi berjalan di browser, dibangun dengan PHP Native dan MySQL di sisi server, serta Bootstrap 5 dan JavaScript di sisi tampilan, sehingga bisa dipakai dari komputer maupun HP.

## 3. Teknologi yang Digunakan

| Kategori | Teknologi | Kegunaan |
|---|---|---|
| Front end | HTML5 | Struktur halaman |
| | CSS3 | Penyesuaian tampilan di luar Bootstrap |
| | Bootstrap 5.3 | Layout responsive, komponen, tabel, form, modal |
| | JavaScript | Validasi form, live search, konfirmasi hapus, interaksi halaman |
| | Chart.js | Grafik stok di dashboard |
| Back end | PHP 8 Native (PDO) | Logika aplikasi, autentikasi, CRUD, import dan export |
| Database | MySQL | Penyimpanan data |
| Tools | VS Code, XAMPP, browser, phpMyAdmin | Pengembangan, server lokal, dan pengujian |

Seluruh pustaka front end (Bootstrap dan Chart.js) dimuat dari CDN sehingga tidak perlu proses instalasi tambahan.

## 4. Fitur Aplikasi

### 4.1 Fitur Inti

| No | Fitur | Penjelasan |
|---|---|---|
| 1 | Login dan logout | Autentikasi pengguna. Password disimpan dengan `password_hash()` dan diperiksa dengan `password_verify()`. Sesi diregenerasi setelah login. |
| 2 | Dashboard | Menampilkan jumlah jenis barang, total stok, jumlah kategori, jumlah supplier, daftar stok menipis, dan grafik. |
| 3 | CRUD barang | Tambah, lihat, ubah, dan hapus data barang (kode, nama, kategori, supplier, satuan, stok, stok minimum, foto). |
| 4 | CRUD kategori | Kelola kategori barang. |
| 5 | CRUD supplier | Kelola data pemasok (nama, telepon, alamat). |
| 6 | Pencarian | Cari barang berdasarkan kode, nama, atau kategori. |
| 7 | Stok masuk dan keluar | Mencatat perubahan stok. Stok otomatis bertambah atau berkurang dan tidak boleh bernilai minus. |
| 8 | Validasi form | Dilakukan tiga lapis: atribut HTML, JavaScript, dan PHP di server. |
| 9 | Tampilan responsive | Nyaman dipakai di desktop dan HP. |
| 10 | Keamanan dasar | Prepared statements (PDO), token CSRF di setiap form POST, escape output dengan `htmlspecialchars()`. |

### 4.2 Fitur Tambahan yang Direncanakan

| No | Fitur | Penjelasan |
|---|---|---|
| 1 | Peringatan stok menipis | Setiap barang punya batas stok minimum. Barang yang stoknya sama dengan atau di bawah batas itu diberi badge merah di tabel dan muncul sebagai kartu peringatan di dashboard. |
| 2 | Live search tanpa reload | Hasil pencarian muncul saat pengguna mengetik. JavaScript memanggil endpoint PHP dengan `fetch()` dan hanya memperbarui isi tabel, jadi halaman tidak dimuat ulang. |
| 3 | Upload foto barang | Setiap barang bisa diberi foto. File divalidasi (hanya JPG dan PNG, ukuran maksimal 2 MB), diberi nama acak, lalu disimpan di folder `uploads/`. Thumbnail tampil di tabel barang. |
| 4 | Riwayat stok masuk dan keluar | Setiap perubahan stok tercatat sebagai satu baris transaksi: barang, jenis, jumlah, keterangan, waktu, dan pengguna yang mencatat. Riwayat bisa difilter berdasarkan barang, jenis, dan tanggal. |
| 5 | Role pengguna (Admin dan Staf) | Admin bisa mengelola semua data, menghapus data, dan mengelola akun pengguna. Staf hanya bisa melihat data dan mencatat stok masuk dan keluar. Pembatasan diperiksa di server, bukan hanya dengan menyembunyikan tombol. |
| 6 | Rekomendasi restock otomatis | Sistem menghitung rata-rata pemakaian harian dari transaksi keluar 30 hari terakhir. Barang yang stoknya di bawah batas minimum atau diperkirakan habis dalam 7 hari masuk daftar restock, lengkap dengan nama supplier dan saran jumlah beli. Daftar ini bisa dicetak sebagai surat pesanan. |
| 7 | Import dan export data | Export data barang dan riwayat transaksi ke file CSV yang bisa dibuka di Excel. Import data barang dari file CSV dengan pemeriksaan format dan kode barang ganda. |
| 8 | Grafik stok | Dashboard menampilkan grafik batang stok per barang atau per kategori, dan grafik garis transaksi masuk dan keluar per hari menggunakan Chart.js. |

### 4.3 Hak Akses Peran

| Fitur | Admin | Staf |
|---|---|---|
| Login, logout, dashboard | Ya | Ya |
| Melihat dan mencari barang | Ya | Ya |
| Mencatat stok masuk dan keluar | Ya | Ya |
| Melihat riwayat transaksi | Ya | Ya |
| Tambah dan ubah barang, kategori, supplier | Ya | Tidak |
| Hapus data | Ya | Tidak |
| Import data | Ya | Tidak |
| Export data dan lihat rekomendasi restock | Ya | Ya |
| Kelola akun pengguna | Ya | Tidak |

## 5. Desain UI

### 5.1 Konsep Tampilan

Tampilan dibuat bersih dan sederhana supaya mudah dipakai oleh pemilik toko yang tidak terbiasa dengan aplikasi rumit. Semua halaman memakai kerangka yang sama: navbar di atas dan konten di tengah dalam container Bootstrap.

| Elemen | Pilihan |
|---|---|
| Warna utama | Biru tua `#143D6B` (navbar, tombol utama) |
| Warna aksen | Kuning `#F2B705` (garis kartu statistik) |
| Warna latar | Abu terang `#F3F6FA` |
| Warna status | Merah untuk stok menipis, hijau untuk stok masuk, oranye untuk stok keluar |
| Font | Font bawaan Bootstrap (system font) |
| Komponen | Card, table-responsive, form-control, modal, badge, alert dari Bootstrap 5 |

### 5.2 Peta Halaman

| Halaman | File | Akses |
|---|---|---|
| Login | `login.php` | Umum |
| Dashboard | `index.php` | Admin, Staf |
| Data barang | `barang.php` | Admin, Staf (staf hanya lihat) |
| Data kategori | `kategori.php` | Admin |
| Data supplier | `supplier.php` | Admin |
| Stok masuk dan keluar | `stok.php` | Admin, Staf |
| Riwayat transaksi | `riwayat.php` | Admin, Staf |
| Rekomendasi restock | `restock.php` | Admin, Staf |
| Import dan export | `impor.php`, `ekspor.php` | Admin (import), Admin dan Staf (export) |
| Kelola pengguna | `users.php` | Admin |

### 5.3 Rancangan Tiap Halaman

**Login.** Kartu login di tengah layar dengan kolom username dan password serta tombol Masuk. Pesan kesalahan tampil sebagai alert di atas form.

**Dashboard.** Dari atas ke bawah: (1) empat kartu statistik berjajar (jenis barang, total stok, kategori, supplier), (2) kartu peringatan merah berisi jumlah barang stok menipis, (3) dua grafik berdampingan, yaitu batang stok per kategori dan garis transaksi 7 hari terakhir, (4) tabel barang stok menipis dengan baris berwarna kuning, (5) lima transaksi terakhir. Di layar HP semua bagian ini tersusun vertikal.

**Data barang.** Bagian atas berisi kolom live search dan tombol Tambah Barang (admin). Di bawahnya tabel dengan kolom foto, kode, nama, kategori, supplier, stok, satuan, dan aksi. Stok yang menipis diberi badge merah. Form tambah dan ubah muncul dalam modal. Tombol Hapus meminta konfirmasi lebih dulu.

**Kategori dan supplier.** Satu form singkat di atas dan tabel data di bawahnya, masing-masing dengan kolom pencarian.

**Stok masuk dan keluar.** Satu baris form berisi pilihan barang (menampilkan stok saat ini), jenis transaksi, jumlah, dan keterangan, lalu tombol Simpan. Di bawahnya tabel 100 transaksi terakhir.

**Riwayat transaksi.** Tabel lengkap dengan filter barang, jenis, dan rentang tanggal, serta tombol export CSV.

**Rekomendasi restock.** Tabel berisi barang yang perlu dibeli: stok sekarang, stok minimum, rata-rata pemakaian per hari, perkiraan habis dalam berapa hari, supplier, dan saran jumlah beli. Ada tombol Cetak.

**Import dan export.** Form unggah file CSV dengan tautan template, dan tombol export untuk data barang dan transaksi.

**Kelola pengguna.** Tabel akun dengan kolom nama, username, role, dan aksi. Form tambah akun memuat pilihan role Admin atau Staf.

### 5.4 Responsive

Layout memakai sistem grid Bootstrap (`col-6 col-md-3` dan sejenisnya). Navbar menjadi menu hamburger di layar kecil, dan semua tabel dibungkus `table-responsive` supaya bisa digeser ke samping di HP.

## 6. Desain Tabel Database

Nama database: `db_simpan`. Mesin penyimpanan InnoDB dengan karakter set utf8mb4. Terdiri dari lima tabel.

### 6.1 Tabel `users`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| nama | VARCHAR(100) | Nama lengkap pengguna |
| username | VARCHAR(50) | Unik, wajib diisi |
| password | VARCHAR(255) | Hasil `password_hash()` |
| role | ENUM('admin','staf') | Hak akses, default 'staf' |
| created_at | DATETIME | Default waktu sekarang |

### 6.2 Tabel `kategori`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| nama | VARCHAR(100) | Unik, wajib diisi |

### 6.3 Tabel `supplier`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| nama | VARCHAR(100) | Wajib diisi |
| telepon | VARCHAR(20) | Wajib diisi |
| alamat | VARCHAR(200) | Wajib diisi |

### 6.4 Tabel `barang`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| kode | VARCHAR(20) | Unik, contoh ATK001 |
| nama | VARCHAR(100) | Nama barang |
| kategori_id | INT | Foreign key ke `kategori.id` |
| supplier_id | INT | Foreign key ke `supplier.id` |
| satuan | VARCHAR(20) | pcs, rim, box, dan sebagainya |
| stok | INT | Jumlah stok saat ini, default 0 |
| stok_min | INT | Batas stok minimum untuk peringatan, default 5 |
| foto | VARCHAR(255) | Nama file foto, boleh kosong |

### 6.5 Tabel `transaksi`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary key |
| barang_id | INT | Foreign key ke `barang.id` |
| user_id | INT | Foreign key ke `users.id`, pencatat transaksi |
| jenis | ENUM('masuk','keluar') | Jenis transaksi |
| jumlah | INT | Jumlah barang, minimal 1 |
| keterangan | VARCHAR(200) | Catatan, boleh kosong |
| tanggal | DATETIME | Default waktu sekarang |

### 6.6 Relasi Antar Tabel

| Relasi | Jenis | Penjelasan |
|---|---|---|
| kategori ke barang | 1 ke banyak | Satu kategori memiliki banyak barang |
| supplier ke barang | 1 ke banyak | Satu supplier memasok banyak barang |
| barang ke transaksi | 1 ke banyak | Satu barang punya banyak riwayat transaksi |
| users ke transaksi | 1 ke banyak | Satu pengguna mencatat banyak transaksi |

Barang yang sudah memiliki transaksi, serta kategori dan supplier yang masih dipakai barang, tidak bisa dihapus agar riwayat data tetap utuh. Rekomendasi restock tidak punya tabel sendiri karena dihitung langsung dari tabel `barang` dan `transaksi`.

```mermaid
erDiagram
    kategori ||--o{ barang : memiliki
    supplier ||--o{ barang : memasok
    barang ||--o{ transaksi : tercatat
    users ||--o{ transaksi : mencatat

    users {
        int id PK
        varchar nama
        varchar username
        varchar password
        enum role
        datetime created_at
    }
    kategori {
        int id PK
        varchar nama
    }
    supplier {
        int id PK
        varchar nama
        varchar telepon
        varchar alamat
    }
    barang {
        int id PK
        varchar kode
        varchar nama
        int kategori_id FK
        int supplier_id FK
        varchar satuan
        int stok
        int stok_min
        varchar foto
    }
    transaksi {
        int id PK
        int barang_id FK
        int user_id FK
        enum jenis
        int jumlah
        varchar keterangan
        datetime tanggal
    }
```

## 7. Arsitektur Aplikasi

### 7.1 Front End

| Bagian | Isi |
|---|---|
| Struktur | HTML5, halaman dirender oleh PHP dengan template header dan footer yang dipakai bersama |
| Gaya | Bootstrap 5.3 dari CDN, ditambah `assets/style.css` untuk warna dan penyesuaian kecil |
| Interaksi | `assets/app.js`: validasi form, konfirmasi hapus, live search lewat `fetch()`, dan pengaturan tampilan grafik |
| Grafik | Chart.js dari CDN, data diambil dari endpoint JSON |

### 7.2 Back End

| Bagian | Isi |
|---|---|
| Bahasa | PHP 8 Native tanpa framework |
| Koneksi database | PDO dengan prepared statements, diatur di `config.php` |
| Autentikasi | Sesi PHP, `password_hash()` dan `password_verify()`, `session_regenerate_id()` setelah login |
| Otorisasi | Fungsi pemeriksa role dipanggil di awal setiap halaman yang dibatasi |
| Keamanan form | Token CSRF pada semua form POST, escape output, validasi input di server |
| Endpoint JSON | `api_barang.php` untuk live search, `api_grafik.php` untuk data grafik |
| Upload | Validasi tipe dan ukuran file, nama file diacak, disimpan di `uploads/` |
| Import dan export | Baca dan tulis CSV memakai `fgetcsv()` dan `fputcsv()` |

### 7.3 Alur Pencatatan Stok

1. Pengguna memilih barang, jenis transaksi, dan jumlah di halaman Stok, lalu menekan Simpan.
2. JavaScript dan atribut HTML memeriksa form sebelum dikirim.
3. `stok.php` memeriksa token CSRF, hak akses, dan validitas input.
4. Server memulai transaksi database, memperbarui kolom `stok` hanya jika hasilnya tidak minus, lalu menambah baris di tabel `transaksi`.
5. Jika berhasil, database di-commit dan pengguna kembali ke halaman Stok dengan pesan sukses. Jika stok tidak cukup, proses dibatalkan.

### 7.4 Struktur Folder

| Lokasi | Isi |
|---|---|
| `simatk/config.php` | Koneksi database, fungsi bantu, layout |
| `simatk/login.php`, `logout.php` | Autentikasi |
| `simatk/index.php` | Dashboard |
| `simatk/barang.php`, `kategori.php`, `supplier.php` | CRUD data master |
| `simatk/stok.php`, `riwayat.php` | Stok masuk dan keluar, riwayat transaksi |
| `simatk/restock.php` | Rekomendasi restock |
| `simatk/impor.php`, `ekspor.php` | Import dan export CSV |
| `simatk/users.php` | Kelola pengguna (admin) |
| `simatk/api_barang.php`, `api_grafik.php` | Endpoint JSON |
| `simatk/assets/` | `style.css`, `app.js` |
| `simatk/uploads/` | Foto barang |
| `simatk/database.sql` | Skrip pembuatan database dan data contoh |
| `simatk/README.md` | Petunjuk instalasi dan penggunaan |
