# 🧺 LaundryKu — Sistem Informasi Manajemen Laundry

**LaundryKu** adalah aplikasi Sistem Informasi Manajemen Laundry berbasis web yang dirancang untuk memudahkan operasional usaha laundry dalam mengelola data pelanggan, jenis layanan, pencatatan transaksi dengan kalkulator tarif otomatis, pemantauan status pengerjaan, hingga rekapitulasi laporan keuangan.

Proyek ini dikembangkan sebagai bagian dari tugas **Asesmen Sumatif Akhir Semester (ASAS) — Kompetensi Keahlian Rekayasa Perangkat Lunak (RPL)**.

---

## ✨ Fitur Utama

### 1. Autentikasi & Hak Akses Multi-Role
* **Login & Registrasi Akun**: Mendukung pembuatan akun baru dan login berdasarkan role pengguna (**Admin** & **Kasir**) dilengkapi fitur *Ingat sesi saya*.
* **Pembatasan Hak Akses**:
  * **Admin**: Akses penuh ke seluruh fitur, termasuk CRUD Data Layanan, Pencatatan Transaksi, Rekap Keuangan, dan Analitik Khusus Admin.
  * **Kasir**: Akses operasional untuk mencatat transaksi baru, memperbarui status pengerjaan, dan melihat rekap transaksi.

### 2. Dashboard Operasional & Analitik
* **Ringkasan Statistik Real-Time**: Menampilkan jumlah order *Sedang Proses*, *Selesai Dicuci*, *Pendapatan Lunas*, dan *Total Pemasukan*.
* **Visualisasi Grafik (Khusus Admin)**:
  * Grafik batang **Tren Transaksi 7 Hari Terakhir**.
  * Grafik perbandingan **Pendapatan per Jenis Layanan**.
  * Diagram **Rasio Status Order & Rasio Pembayaran**.
* **Daftar Transaksi Terbaru**: Menampilkan ringkasan order paling baru yang masuk ke sistem.

### 3. Manajemen Data Layanan (CRUD)
* Kelola daftar paket layanan cuci (Tambah, Lihat, Ubah, dan Hapus) lengkap dengan tarif per kilogram dan estimasi waktu pengerjaan:
  * **Reguler**: Rp 7.000/kg *(3–4 hari)*
  * **Ekspres**: Rp 12.000/kg *(1–2 hari)*
  * **Superkilat**: Rp 25.000/kg *(5 jam selesai)*
  * *Serta dukungan penambahan layanan kustom lainnya (contoh: Cuci Bed Cover).*

### 4. Pencatatan Transaksi & Kalkulator Tarif Real-Time
* Input data transaksi pelanggan meliputi Nama Pelanggan, Nomor HP/WhatsApp, Pilihan Layanan, Berat Cucian (kg), dan Status Pembayaran (*Lunas* / *Belum Lunas*).
* **Kalkulator Tarif Otomatis**: Menghitung estimasi biaya (`Berat × Harga Layanan`) secara *real-time* di sisi layar sebelum transaksi disimpan.

### 5. Rekap Transaksi, Update Status & Cetak Laporan
* **Update Status 1-Klik**: Mengubah status pengerjaan cucian dari **Proses** menjadi **Selesai**.
* **Rekap Keuangan**: Ringkasan total pemasukan keseluruhan, transaksi lunas, dan tagihan belum lunas.
* **Cetak Rekap Order**: Fitur cetak laporan rekapitulasi transaksi langsung dari aplikasi.

### 6. Desain Responsif (Desktop & Mobile)
* Menggunakan **Sidebar Navigasi** untuk tampilan layar desktop dan **Bottom Navigation Bar** yang intuitif saat diakses melalui perangkat mobile.

---

## 🗄️ Struktur Database

Aplikasi ini menggunakan 3 tabel utama yang saling berelasi:
1. **`users`**: Menyimpan data akun pengguna (`id`, `name`, `email`, `password`, `role`).
2. **`layanans`**: Menyimpan master jenis layanan (`id`, `nama_layanan`, `harga_per_kg`, `estimasi_waktu`).
3. **`transaksis`**: Menyimpan data transaksi yang berelasi dengan tabel `layanans` melalui foreign key `layanan_id` (`id`, `kode_transaksi`, `nama_pelanggan`, `no_hp`, `layanan_id`, `berat_kg`, `total_harga`, `status_bayar`, `status_pengerjaan`).

---

## 🛠️ Teknologi yang Digunakan

* **Backend**: PHP & Laravel Framework
* **Frontend**: Blade Template, Tailwind CSS, Vanilla JavaScript
* **Database**: SQLite / MySQL

---

## 🚀 Cara Instalasi & Menjalankan Proyek

1. **Clone repositori ini**
   ```bash
   git clone [https://github.com/Ilham6648/laundryku.git](https://github.com/Ilham6648/laundryku.git)
   cd laundryku
   ```

2. **Install dependensi PHP & Frontend**
   ```bash
   composer install
   npm install && npm run build
   ```

3. **Konfigurasi file environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Jalankan migrasi database & seeder**
   *(Pastikan koneksi database di `.env` sudah sesuai, atau gunakan SQLite)*
   ```bash
   php artisan migrate --seed
   ```

5. **Jalankan server lokal**
   ```bash
   php artisan serve
   ```
   Buka browser dan akses `http://127.0.0.1:8000`.

---

## 🔐 Akun Pengujian Default

| Role | Email | Password | Hak Akses |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@laundry.com` | `password` | Akses penuh (Dashboard, Analitik, CRUD Layanan, Transaksi, Rekap) |
| **Kasir** | `kasir@laundry.com` | `password` | Operasional (Dashboard, Input & Update Transaksi, Rekap) |

---

## 📸 Tangkapan Layar Aplikasi

| Halaman Login | Halaman Registrasi |
| :---: | :---: |
| ![Login](screenshots/login.png) | ![Register](screenshots/register.png) |

| Dashboard Operasional | Data Layanan (CRUD) |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Layanan](screenshots/layanan.png) |

| Catat Transaksi Baru | Rekap Transaksi (Mobile View) |
| :---: | :---: |
| ![Transaksi](screenshots/transaksi.png) | ![Rekap Mobile](screenshots/rekap-mobile.png) |
