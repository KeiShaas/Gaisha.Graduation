# Gaisha Graduate — Sistem Konsultasi & Pemesanan Wisuda

Aplikasi web berbasis **PHP Native (PDO) + MySQL** yang mengimplementasikan alur konsultasi paket wisuda AI, pemilihan jadwal & lokasi real-time (*soft-lock* 15 menit), serta checkout & verifikasi pembayaran **Bank Jago** (kode unik 3 digit & konfirmasi manual Admin).

---

## 1. Cara Instalasi di XAMPP

1. **Nyalakan Apache & MySQL:**
   - Buka **XAMPP Control Panel**, lalu klik **Start** pada modul **Apache** dan **MySQL**.
2. **Import Database:**
   - Pastikan folder proyek berada di `C:\xampp\htdocs\stitch_Gaisha\stitch_comprehensive_product_design_brief\`.
   - Buka **phpMyAdmin** (`http://localhost/phpmyadmin`) atau jalankan via terminal MySQL XAMPP:
     ```bat
     C:\xampp\mysql\bin\mysql.exe -u root < database\schema.sql
     C:\xampp\mysql\bin\mysql.exe -u root < database\seed.sql
     ```
   - Konfigurasi koneksi default XAMPP (`localhost`, user `root`, password kosong, database `gaisha_graduate`) berada di `config/config.php` dan `config/database.php`.
3. **Buka Aplikasi:**
   - Akses melalui browser: `http://localhost/stitch_Gaisha/stitch_comprehensive_product_design_brief/`

---

## 2. Akun Demo per Role

| Role | Email | Kata Sandi | Halaman Tujuan |
|---|---|---|---|
| **Admin** | `admin@gaisha.id` | `admin123` | `modules/admin/dashboard.php` |
| **Kru (Fotografer)** | `kru@gaisha.id` | `kru123` | `modules/crew/schedule.php` |
| **Pelanggan (Guest)** | *(Tidak wajib login)* | — | `index.php` & `cek-booking.php` |

---

## 3. Daftar Fitur Utama

- **Konsultasi AI & Rekomendasi Paket (`index.php`):** Asisten interaktif pencocokan paket resmi, *quick-reply chips*, dan kalkulator add-on real-time (termasuk hitung DP 50%).
- **Pilih Jadwal & Lokasi Real-Time (`schedule.php`):** Kalender tanggal, status kuota tim kru per slot jam (otomatis memperhitungkan *soft-lock* 15 menit), serta penanda `EXTERNAL_LOCATION` untuk sesi luar kampus.
- **Checkout & Verifikasi Bank Jago (`checkout.php`):** Countdown *soft-lock* 15 menit, pilihan skema **DP 50%** / **Lunas 100%**, kode unik 3 digit, tombol salin rekening & nominal, polling status otomatis, dan upload bukti transfer manual (JPG/PNG, maks 2 MB).
- **Cek Booking (`cek-booking.php`):** Pelacakan status booking & pembayaran pelanggan via Kode Booking + Nomor WhatsApp.
- **Panel Admin (`modules/admin/`):** Dashboard ringkasan, verifikasi pembayaran manual/mutasi, manajemen booking (cari, filter, pagination, ubah status & biaya transport `EXTERNAL_LOCATION`), CRUD paket & add-on, serta manajemen slot jadwal & kuota kru.
- **Panel Kru (`modules/crew/schedule.php`):** Daftar jadwal sesi wisuda aktif lengkap dengan titik temu dan nomor WhatsApp pelanggan.
