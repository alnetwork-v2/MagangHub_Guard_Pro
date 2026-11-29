# 🛡️ MagangHub Guard Pro

Aplikasi desktop Windows ringan untuk **mengingatkan dan melindungi peserta magang** agar tidak lupa melakukan presensi harian di **MagangHub Kemnaker** sebelum mematikan komputer/laptop.

---

## ✨ Fitur Utama
* **Proteksi Shutdown / Restart / Sleep Otomatis:** Mencegah tombol Power, Start Menu, `Alt+F4`, dan perintah `shutdown` jika presensi hari ini belum tercatat. Begitu absen selesai, proteksi otomatis terbuka.
* **Sinkronisasi Latar Belakang:** Mengambil status presensi dan periode magang dari akun MagangHub Anda secara terjadwal di latar belakang tanpa mengganggu aktivitas browser.
* **Pengingat Telegram (Opsional):** Kirim pengingat otomatis ke Telegram pribadi Anda sebelum jam pulang (atau sesuai jadwal kustom) serta konfirmasi jika absen sudah tercatat.
* **Auto-Update Otomatis:** Aplikasi akan memeriksa pembaruan secara berkala dan mengunduh versi terbaru dengan verifikasi keamanan SHA-256.

---

## 🚀 Cara Memulai

### 1. Menjalankan Aplikasi
1. Jalankan **`MagangHub_Guard_Pro.exe`** (klik kanan **Run as Administrator** jika diminta UAC agar proteksi sistem berjalan optimal).
2. Jika muncul peringatan Windows SmartScreen, klik **More info** → **Run anyway**.

### 2. Registrasi Akun Baru
1. Pada bagian atas jendela aplikasi, klik tombol **`Registrasi`**.
2. Isi **Nama Lengkap**, **Email/Username** (min. 4 karakter), dan **Password** (min. 6 karakter).
3. Klik **`Registrasi`**.
   > ⏳ Setelah mendaftar, admin akan menerima notifikasi untuk validasi akun. Jika admin belum memvalidasi dalam **1 jam**, akun Anda akan **aktif secara otomatis**.

### 3. Login & Sinkronisasi Akun MagangHub
1. Masukkan **Email/Username** dan **Password** Anda, lalu klik **`Login`**.
2. Pastikan Anda sudah login ke situs **MagangHub (`monev.maganghub.kemnaker.go.id`)** di browser (Chrome/Edge/Brave).
3. Klik tombol **`⚡ SINKRONISASI OTOMATIS AKUN & PERIODE`** agar nama peserta, periode magang, hari libur, dan status absen hari ini terdeteksi otomatis.

---

## 📱 Pengingat Telegram (Opsional)
Anda bisa mengaktifkan notifikasi pengingat absen ke Telegram pribadi:
1. Buat bot di Telegram melalui **@BotFather** (`/newbot`) untuk mendapatkan **Bot Token**.
2. Buka **Pengaturan Telegram** di aplikasi, masukkan **Bot Token**, lalu klik **Deteksi Chat ID** (setelah mengirim pesan `/start` ke bot Anda).
3. Atur jadwal pengingat (misal **30 menit sebelum jam pulang**) dan klik **Simpan**.

---

## 💻 Batas Perangkat & Logout
* Setiap akun dapat aktif maksimal di **2 perangkat** (laptop/PC) secara bersamaan.
* Jika ingin pindah ke perangkat lain, klik tombol **`🚪 Logout`** pada perangkat lama untuk melepas slot perangkat.

---

## 🖱️ Menu System Tray (Ikon Pojok Kanan Bawah)
Klik kanan ikon **MagangHub Guard Pro** di System Tray Windows untuk akses cepat:
* **Buka Halaman Absen** — Membuka dashboard presensi MagangHub di browser.
* **Cek Status Sekarang** — Memeriksa status absensi terbaru *(batas 1x setiap 2 menit)*.
* **📢 Lihat Informasi Admin** — Membaca pengumuman atau informasi penting dari admin.
* **🔄 Cek Pembaruan Aplikasi** — Memeriksa apakah ada versi terbaru aplikasi.
* **Pengaturan Pengingat Telegram** — Membuka pengaturan notifikasi Telegram.

---

## ❓ Pertanyaan Umum (FAQ)
* **Kenapa saat daftar saya belum bisa langsung login?**
  Akun baru menunggu validasi admin. Jika dalam 1 jam belum divalidasi, akun akan aktif otomatis dan Anda bisa langsung login.
* **Apakah aplikasi ini membuka browser terus-menerus?**
  Tidak. Sinkronisasi berjalan di latar belakang secara terjadwal, bahkan saat Anda sedang memakai browser.
* **Bagaimana cara menghapus aplikasi?**
  Klik tombol **`🗑️ Hapus Aplikasi`** di jendela utama agar seluruh konfigurasi dan jadwal autostart dibersihkan dengan aman.
