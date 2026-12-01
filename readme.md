# MidtransPay for PrestaShop (Community Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PrestaShop](https://img.shields.io/badge/PrestaShop-1.7.8%20%7C%208.x%20%7C%209.x-df0067.svg)](https://www.prestashop-project.org/)
[![Midtrans](https://img.shields.io/badge/Midtrans-Snap%20API-002855.svg)](https://midtrans.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/pulls)

Modul *payment gateway* **Midtrans Snap** berbasis komunitas (open-source) untuk **PrestaShop**. Proyek ini lahir dari kebutuhan pembelajaran e-commerce di lingkungan kampus, tugas akhir, serta dukungan bagi UMKM dan startup lokal yang membutuhkan integrasi Midtrans gratis, modern, dan terus dipelihara untuk versi PrestaShop terbaru.

---

## Mengapa Proyek Ini Dibuat?

Repositori resmi [veritrans/SNAP-Prestashop](https://github.com/veritrans/SNAP-Prestashop) tidak lagi mendapatkan pembaruan resmi untuk PrestaShop 8.x ke atas. Proyek komunitas ini hadir untuk:

1. **Dukungan Lintas Versi PrestaShop:** Menyediakan *branch* dan rilis terpisah agar pengguna PrestaShop lama (1.7.8) maupun terbaru (8.x & 9.x) dapat memilih versi modul yang sesuai.
2. **Ramah Lingkungan Lokal (`localhost`):** Mendukung verifikasi status pembayaran via API secara otomatis/manual agar tetap mudah diuji di Laragon, XAMPP, atau Docker tanpa harus selalu *deploy* ke server publik.
3. **UI/UX Checkout Lebih Modern:** Tampilan opsi pembayaran yang lebih bersih, responsif, dan mendukung tampilan logo kanal pembayaran (QRIS, Virtual Account, E-Wallet, Kartu Kredit/Debit).
4. **Keamanan & Stabilitas Modern:** Validasi *Signature Key* SHA-512 pada webhook, isolasi *scope* Smarty, serta kompatibilitas PHP 8.1 – 8.4+.

---

## Matriks Kompatibilitas Versi

Silakan pilih versi rilis (`.zip`) di halaman **Releases** sesuai dengan versi PrestaShop yang kamu gunakan:

| Track / Branch | Versi PrestaShop | Versi PHP | Smarty | Status |
| :--- | :--- | :--- | :--- | :--- |
| `v1.7-legacy` | 1.7.6 – 1.7.8.x | PHP 7.1 – 7.4 | Smarty 3 | Direncanakan / Maintenance |
| `v8-stable` | 8.0.x – 8.2.x | PHP 8.0 – 8.3 | Smarty 4 | Aktif (Build 1) |
| `v9-next` (`main`) | 9.0.x+ | PHP 8.1 – 8.4+ | Smarty 4/5 | Dalam Pengembangan |

---

## Fitur Utama

- **Mode Sandbox & Production:** Konfigurasi terpisah untuk kunci API (`Server Key` dan `Client Key`) dengan validasi lingkungan.
- **Tampilan Snap Popup & Redirect:** Pilih antara *overlay popup* langsung di halaman checkout atau *redirect* ke halaman Midtrans.
- **Verifikasi Webhook SHA-512:** Validasi `signature_key` otomatis untuk mencegah pemalsuan notifikasi pembayaran.
- **Anti Pembayaran Ganda:** Menangani sesi transaksi *pending* dengan aman agar tidak membuat tagihan berulang.
- **Localhost-Friendly:** Pengecekan ulang status transaksi ke API Midtrans saat pelanggan kembali dari halaman pembayaran (sangat membantu untuk demo tugas kuliah di `localhost`).
- **Safe Upgrade:** Pembaruan modul tidak menghapus konfigurasi API Key yang sudah tersimpan.

---

## Instalasi

### Melalui Back Office PrestaShop
1. Unduh file `.zip` sesuai versi PrestaShop kamu dari halaman [Releases](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases).
2. Masuk ke **Back Office PrestaShop** → **Modules** → **Module Manager**.
3. Klik **Upload a module** dan pilih file `.zip` yang sudah diunduh.
4. Setelah terpasang, klik **Configure** pada modul MidtransPay.

### Melalui CLI (Opsional)
```bash
unzip midtranspay.zip -d /path/to/prestashop/modules/
php bin/console prestashop:module install midtranspay
php bin/console cache:clear
```

---

## Konfigurasi Dasar

1. Daftar atau masuk ke [Midtrans Dashboard](https://dashboard.midtrans.com/) (gunakan mode **Sandbox** untuk uji coba).
2. Masuk ke menu **Settings** → **Access Keys**, lalu salin **Server Key** dan **Client Key**.
3. Masukkan kedua kunci tersebut pada halaman konfigurasi modul di PrestaShop dan pastikan mode (**Sandbox** / **Production**) sesuai.
4. *(Untuk server online/HTTPS)* Salin **Payment Notification URL** dari halaman konfigurasi modul ke **Midtrans Dashboard** → **Settings** → **Configuration** → **Payment Notification URL**.
5. Pastikan mata uang **IDR (Rupiah)** sudah aktif di PrestaShop (**International** → **Localization** → **Currencies**) dan dicentang pada **Payment** → **Preferences**.

---

## Kontribusi & Komunitas

Proyek ini terbuka untuk seluruh mahasiswa, developer, dan pengguna PrestaShop di Indonesia maupun global.

- **Lapor Bug / Kendala:** Buka [GitHub Issues](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/issues) dengan menyertakan versi PrestaShop, versi PHP, dan pesan error/screenshot.
- **Diskusi & Usulan Fitur:** Gunakan tab [GitHub Discussions](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/discussions).
- **Kontribusi Kode:** *Fork* repositori ini, buat *branch* fitur baru, lalu ajukan *Pull Request*.

---

## Atribusi & Disclaimer

- Proyek ini dikembangkan oleh komunitas dengan mengadaptasi dan memodernisasi basis kode open-source dari [veritrans/SNAP-Prestashop](https://github.com/veritrans/SNAP-Prestashop) (MIT License).
- Proyek ini **tidak berafiliasi secara resmi** dengan PT Midtrans maupun PrestaShop SA. Seluruh merek dagang merupakan milik masing-masing pemiliknya.

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**. Lihat file [LICENSE](LICENSE) untuk detail lengkapnya.