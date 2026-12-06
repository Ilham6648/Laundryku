# 🧺 LaundryKu — Sistem Informasi Manajemen Laundry

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-Framework-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**LaundryKu** (*Fresh & Clean Laundry System*) adalah aplikasi web sistem informasi manajemen operasional laundry yang dirancang untuk mempermudah pencatatan transaksi, pengelolaan tarif layanan, pemantauan status cucian, hingga rekapitulasi laporan keuangan secara real-time bagi **Admin** dan **Kasir**.

---

## ✨ Fitur Utama

* **🔐 Autentikasi & Multi-Role Pengguna**
  * Halaman **Masuk** dan **Registrasi Akun Baru** dengan pemilihan role (**Admin** dan **Kasir**).
  * Dukungan fitur *Ingat Sesi Saya* serta notifikasi status sesi pengguna.

* **📊 Dashboard Operasional & Analitik**
  * **Kartu Ringkasan Real-Time**: Memantau jumlah order **Sedang Proses**, **Selesai Dicuci**, **Pendapatan Lunas**, dan **Total Pemasukan**.
  * **Visualisasi Grafik Analitik**: Menampilkan *Tren Transaksi 7 Hari Terakhir*, perbandingan *Pendapatan per Jenis Layanan*, *Rasio Status Order*, serta *Rasio Pembayaran*.
  * **Daftar Transaksi Terbaru**: Akses cepat untuk memantau pesanan terbaru yang masuk ke sistem.

* **🧾 Pencatatan Transaksi & Kalkulator Tarif Real-Time**
  * Form input transaksi baru meliputi nama pelanggan, nomor HP/WhatsApp, jenis layanan, berat cucian dalam kilogram, dan status pembayaran (**Lunas** atau **Belum Lunas**).
  * **Ringkasan Estimasi Biaya Otomatis**: Menghitung tarif per kilogram, estimasi waktu selesai, dan total harga secara langsung saat data diinput.

* **🏷️ Manajemen Data Layanan**
  * Pengelolaan paket layanan laundry seperti *Reguler*, *Cuci Bed Cover*, *Ekspres*, dan *Superkilat*.
  * Mendukung penambahan, pengubahan, dan penghapusan layanan beserta tarif per kilogram, estimasi waktu pengerjaan, dan jumlah riwayat order per layanan.

* **📑 Rekap Transaksi & Laporan Keuangan**
  * Ringkasan total pemasukan keseluruhan, nominal sudah lunas, belum lunas, dan pesanan dalam proses.
  * Dilengkapi fitur filter status transaksi dan tombol **Cetak Rekap Order** untuk kebutuhan laporan.

* **📱 Antarmuka Responsif**
  * Tampilan menyesuaikan perangkat pengguna, lengkap dengan menu navigasi *sidebar* pada layar desktop dan *bottom navigation bar* pada layar mobile.

---

## 🛠️ Teknologi yang Digunakan

* **Backend**: PHP, Laravel
* **Frontend**: Blade Template, CSS, JavaScript
* **Database**: MySQL / MariaDB

---

## 📸 Cuplikan Antarmuka

> *Simpan gambar tangkapan layar aplikasi ke dalam folder `screenshots/` agar tampil otomatis di bawah ini.*

| Halaman Login | Dashboard Operasional |
| :---: | :---: |
| ![Login](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) |

| Catat Transaksi Baru | Data Layanan Laundry |
| :---: | :---: |
| ![Transaksi](screenshots/transaksi.png) | ![Layanan](screenshots/layanan.png) |

| Rekap Transaksi & Mobile View | Registrasi Akun |
| :---: | :---: |
| ![Rekap](screenshots/rekap.png) | ![Register](screenshots/register.png) |

---

## 🚀 Cara Instalasi

1. **Clone repository ini**
   ```bash
   git clone [https://github.com/username-anda/laundryku.git](https://github.com/username-anda/laundryku.git)
   cd laundryku
