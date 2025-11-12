# Aplikasi Manajemen Keuangan

Aplikasi PHP MySQL sederhana untuk mengelola data keuangan dengan fitur CRUD (Create, Read, Update, Delete).

## Fitur

- ✅ Tambah data keuangan baru
- ✅ Edit/Update data keuangan
- ✅ Ubah status menjadi "Hapus"
- ✅ Tampilan data dalam tabel
- ✅ Interface responsif dan modern
- ✅ Validasi form

## Field Database

- **ID**: Auto increment (Primary Key)
- **Nama**: Nama transaksi/hutang
- **Nominal**: Jumlah nominal (Decimal)
- **Sisa Hutang**: Jumlah sisa hutang (Decimal)
- **Status**: Belum / Hapus (ENUM)
- **Created At**: Timestamp otomatis

## Cara Instalasi

### 1. Persiapan

Pastikan Anda sudah menginstall:
- XAMPP (atau web server lain dengan PHP dan MySQL)
- Browser web

### 2. Setup Database

1. Buka phpMyAdmin (http://localhost/phpmyadmin)
2. Import file `database.sql` atau jalankan query yang ada di file tersebut
3. Database `manajemen_keuangan` dan tabel `keuangan` akan otomatis dibuat

### 3. Konfigurasi

1. Copy semua file ke folder `htdocs/uji_kolaborasi/` di XAMPP
2. Buka file `config.php` dan sesuaikan konfigurasi database jika perlu:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'manajemen_keuangan');
   ```

### 4. Menjalankan Aplikasi

1. Start Apache dan MySQL di XAMPP Control Panel
2. Buka browser dan akses: `http://localhost/uji_kolaborasi/index.php`

## Cara Penggunaan

### Menambah Data
1. Isi form di bagian atas dengan:
   - Nama transaksi
   - Nominal
   - Sisa Hutang
   - Status (Belum/Hapus)
2. Klik tombol "Tambah"

### Mengedit Data
1. Klik tombol "Edit" pada baris data yang ingin diubah
2. Form akan terisi otomatis dengan data yang dipilih
3. Ubah data sesuai kebutuhan
4. Klik tombol "Update"

### Mengubah Status Menjadi Hapus
1. Klik tombol "Hapus" pada baris data
2. Konfirmasi aksi
3. Status akan berubah menjadi "Hapus" dan baris akan ditandai dengan warna berbeda

## Struktur File

```
uji_kolaborasi/
├── config.php          # Konfigurasi database
├── index.php           # Halaman utama (CRUD)
├── style.css           # Styling CSS
├── database.sql        # Script database
└── README.md          # Dokumentasi
```

## Teknologi yang Digunakan

- PHP (Backend)
- MySQL (Database)
- HTML5 (Struktur)
- CSS3 (Styling)
- JavaScript (Interaksi)

## Keamanan

Aplikasi ini menggunakan:
- `mysqli_real_escape_string()` untuk mencegah SQL Injection
- `htmlspecialchars()` untuk mencegah XSS
- Validasi input di sisi server

## Catatan

- Status "Hapus" adalah soft delete, data tidak benar-benar dihapus dari database
- Format currency menggunakan format Indonesia (Rp)
- Aplikasi sudah responsif untuk tampilan mobile

## Lisensi

Free to use untuk keperluan belajar dan pengembangan.
