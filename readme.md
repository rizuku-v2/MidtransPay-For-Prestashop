# MidtransPay for PrestaShop (Community Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Base Version](https://img.shields.io/badge/Base-veritrans%2FSNAP--Prestashop%20v2.8.1-orange.svg)](https://github.com/veritrans/SNAP-Prestashop)
[![PrestaShop](https://img.shields.io/badge/PrestaShop-1.6%20%7C%201.7%20%7C%208.x%20%7C%209.x-df0067.svg)](https://www.prestashop-project.org/)
[![Midtrans](https://img.shields.io/badge/Midtrans-Snap%20API-002855.svg)](https://midtrans.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/pulls)

**MidtransPay for PrestaShop (Community Edition)** adalah modul *payment gateway* **Midtrans Snap** berbasis *open-source* yang dikembangkan dan dipelihara oleh komunitas. Modul ini memungkinkan toko online PrestaShop menerima pembayaran melalui berbagai kanal lokal Indonesia maupun internasional secara gratis, transparan, dan terus diperbarui mengikuti perkembangan PrestaShop.

---

## Daftar Isi

1. [Apa Fungsi Modul Ini?](#apa-fungsi-modul-ini)
2. [Latar Belakang & Tujuan Proyek](#latar-belakang--tujuan-proyek)
3. [Matriks Kompatibilitas Versi](#matriks-kompatibilitas-versi)
4. [Fitur Utama](#fitur-utama)
5. [Persyaratan Sistem (Requirement)](#persyaratan-sistem-requirement)
6. [Instalasi](#instalasi)
7. [Konfigurasi](#konfigurasi)
8. [Redirect atau Popup?](#redirect-atau-popup)
9. [Mendaftarkan Payment Notification URL](#mendaftarkan-payment-notification-url)
10. [Pengaturan Mata Uang (IDR)](#pengaturan-mata-uang-idr)
11. [Cara Kerja & Siklus Pesanan](#cara-kerja--siklus-pesanan)
12. [Uji Coba (Sandbox) Sebelum Go-Live](#uji-coba-sandbox-sebelum-go-live)
13. [Uninstall](#uninstall)
14. [Pertanyaan Umum & Kendala (Troubleshooting)](#pertanyaan-umum--kendala-troubleshooting)
15. [Changelog](#changelog)
16. [Kontribusi & Komunitas](#kontribusi--komunitas)
17. [Disclaimer & Atribusi](#disclaimer--atribusi)
18. [Lisensi](#lisensi)

---

## Apa Fungsi Modul Ini?

Modul ini menambahkan opsi pembayaran **Midtrans Snap** pada halaman checkout PrestaShop. Saat dipilih, pelanggan dapat menyelesaikan pembayaran menggunakan seluruh metode yang diaktifkan pada akun Midtrans merchant, meliputi:

- **Transfer Bank / Virtual Account:** BCA, BNI, BRI, Mandiri, Permata, CIMB Niaga, dan jaringan ATM Bersama/Prima/Alto.
- **E-Wallet:** GoPay, ShopeePay, Dana, dan dompet digital lain yang didukung Midtrans.
- **QRIS:** Pembayaran instan melalui pemindaian kode QR dari aplikasi perbankan maupun e-wallet.
- **Kartu Kredit / Debit:** Visa, Mastercard, JCB, dan Amex (mendukung 3DS).
- **Gerai Retail & Lainnya:** Indomaret, Alfamart, Akulaku, Kredivo, serta metode lain sesuai pengaturan di Midtrans Dashboard.

---

## Latar Belakang & Tujuan Proyek

Modul resmi Midtrans ([veritrans/SNAP-Prestashop](https://github.com/veritrans/SNAP-Prestashop) v2.8.1) berhenti dikembangkan dengan dukungan mentok di **PrestaShop 1.6 dan 1.7 (*Tested up to v1.7*, PHP 5.4+)** dan belum mendapatkan pembaruan resmi selama bertahun-tahun.

Proyek komunitas ini dimulai dari basis *open-source* tersebut (MIT License) untuk menjawab empat kebutuhan nyata:
1. **Media Pembelajaran Kampus:** Banyak mata kuliah *E-Commerce* di perguruan tinggi menggunakan PrestaShop baik secara lokal (`localhost`) maupun *online*.
2. **Dukungan UMKM & Startup Lokal:** Menyediakan modul pembayaran Midtrans gratis, aman, dan dapat diaudit kodenya tanpa biaya lisensi.
3. **Kesinambungan Lintas Versi:** Menjembatani celah kompatibilitas dari PrestaShop 1.6/1.7 menuju **PrestaShop 8.x** dan **PrestaShop 9.x** (termasuk PHP 8.1–8.5 dan tema Hummingbird).
4. **Pengembangan Terbuka:** Memungkinkan siapa pun melaporkan bug, mengusulkan fitur, dan berkontribusi langsung melalui GitHub Issues, Discussions, dan Pull Requests.

---

## Matriks Kompatibilitas Versi

Pengguna dapat memilih rilis modul (`.zip`) di halaman **[Releases](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases)** sesuai dengan versi PrestaShop yang digunakan:

| Track / Branch | Versi PrestaShop | Versi PHP | Engine & Tema | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Base (Initial Release)** | 1.6.x – 1.7.x | PHP 5.4 – 7.4 | Smarty 3 (Classic / Default-Bootstrap) | **Tersedia (Basis v2.8.1)** |
| **`v1.7-legacy`** | 1.7.6 – 1.7.8.11 | PHP 7.1.3 – 7.4 | Smarty 3.1.x (Classic) | Direncanakan |
| **`v8-stable`** | 8.0.x – 8.2.9 | PHP 7.2.5 – 8.3 | Symfony 4.4, Smarty 4 (Classic) | Direncanakan |
| **`v9-next`** | 9.0.x – 9.2.1+ | PHP 8.1 – 8.5 | Symfony 6.4, Smarty 4, Twig, Hummingbird 2.x | Direncanakan |

> **Catatan:** Modul versi lawas (basis 1.6/1.7) tidak dapat langsung dijalankan di PrestaShop 8.x maupun 9.x karena perubahan besar pada PHP 8+, penghapusan *hook* & *method* lawas, serta struktur tema baru. Gunakan rilis yang sesuai dengan versi PrestaShop Anda.

---

## Fitur Utama

- **Mode Sandbox & Production:** Uji coba transaksi secara penuh menggunakan kredensial Sandbox sebelum beralih ke Production.
- **Mode Tampilan Redirect & Popup (Snap):** Pilih antara membawa pelanggan ke halaman pembayaran Midtrans (*Redirect*) atau menampilkan *overlay popup* langsung di halaman checkout toko (*Popup*).
- **Verifikasi Notifikasi (Webhook):** Menerima notifikasi pembayaran secara instan dari server Midtrans untuk memperbarui status pesanan secara otomatis (khususnya Virtual Account dan Gerai Retail).
- **Verifikasi Keamanan & Nominal *(Roadmap Community Build)*:** Validasi `signature_key` SHA-512, pencegahan pembayaran ganda (*idempotency*), serta pengecekan ulang status via API agar tetap berjalan lancar di lingkungan lokal (`localhost`).
- **Tampilan Checkout Modern *(Roadmap Community Build)*:** Aset logo transparan adaptif dan tampilan pilihan pembayaran yang rapi di tema *Classic* maupun *Hummingbird*.
- **Safe Upgrade *(Roadmap Community Build)*:** Pembaruan modul tidak menghapus konfigurasi *Server Key* dan *Client Key* yang sudah tersimpan.

---

## Persyaratan Sistem (Requirement)

Pastikan seluruh persyaratan berikut telah terpenuhi sebelum melakukan instalasi:

| Kebutuhan | Keterangan |
| :--- | :--- |
| **PrestaShop** | Sesuai matriks versi di atas (Rilis awal: 1.6.x – 1.7.x; Build komunitas selanjutnya: 8.x – 9.x). |
| **Versi PHP** | Mengikuti syarat versi PrestaShop yang digunakan + ekstensi `cURL`, `JSON`, `OpenSSL`, dan `mbstring` aktif. |
| **Protokol HTTPS** | **Wajib HTTPS** untuk lingkungan *Production* dan penerimaan *Webhook* Midtrans. Untuk praktikum di `localhost` (Laragon/XAMPP), dapat menggunakan HTTP dengan mode Sandbox. |
| **Akun Midtrans** | Daftar gratis di [midtrans.com](https://midtrans.com/). Akun baru langsung mendapatkan akses **Sandbox**; untuk **Production** diperlukan verifikasi dokumen bisnis oleh Midtrans. |
| **Server Key & Client Key** | Diperoleh dari **Midtrans Dashboard** → **Settings** → **Access Keys**. |
| **Mata Uang** | **IDR (Rupiah)** aktif di PrestaShop. |

> **Penting:** Lingkungan **Sandbox** dan **Production** memiliki pasangan *Server Key* dan *Client Key* yang **berbeda**. Pastikan kunci yang dimasukkan selalu cocok dengan mode yang dipilih.

---

## Instalasi

### 1. Dari Back Office PrestaShop (Disarankan)
1. Unduh file `.zip` modul sesuai versi PrestaShop Anda dari halaman [Releases](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases).
2. Masuk ke **Back Office PrestaShop** → **Modules** → **Module Manager**.
3. Klik tombol **Upload a module**, lalu pilih file `midtranspay.zip`.
4. Setelah proses unggah selesai, cari modul **MidtransPay** di daftar modul dan pastikan statusnya aktif (*Enabled*).
5. Klik **Configure** untuk mulai melakukan pengaturan.

### 2. Dari Command Line / CLI (PrestaShop 1.7.x / 8.x / 9.x)
```bash
# Ekstrak file ZIP ke direktori modules PrestaShop
unzip midtranspay.zip -d /path/to/prestashop/modules/

# Instal modul melalui konsol PrestaShop
php bin/console prestashop:module install midtranspay

# Bersihkan cache
php bin/console cache:clear
```

---

## Konfigurasi

Buka **Back Office** → **Modules** → **Module Manager** → cari **MidtransPay** → klik **Configure**.

| Field / Pengaturan | Wajib | Keterangan |
| :--- | :---: | :--- |
| **Environment / Mode** | Ya | Pilih **Sandbox** saat tahap uji coba/praktikum, atau **Production** saat toko sudah siap menerima transaksi nyata. |
| **Server Key** | Ya | Salin dari **Midtrans Dashboard** → **Settings** → **Access Keys**. Digunakan di sisi server untuk membuat token Snap dan memverifikasi transaksi. |
| **Client Key** | Ya *(untuk Popup)* | Salin dari halaman yang sama dengan *Server Key*. Digunakan pada skrip `snap.js` di sisi browser saat memakai mode Popup. |
| **Display Mode** | Tidak | Pilih **Popup** (Snap tampil sebagai *overlay* di halaman checkout) atau **Redirect** (pelanggan diarahkan ke halaman Midtrans). |
| **Payment Notification URL** | Disarankan *(Online)* | URL endpoint notifikasi (misal: `https://domainanda.com/module/midtranspay/notification`). Salin URL ini ke Midtrans Dashboard. |
| **Finish / Unfinish / Error Redirect URL** | Disarankan | URL pengalihan setelah pelanggan menyelesaikan, menunda, atau membatalkan pembayaran di halaman Midtrans. |

Klik **Save** setelah seluruh pengaturan diisi.

---

## Redirect atau Popup?

- **Popup (Snap Overlay):** Jendela pembayaran Midtrans muncul langsung di atas halaman checkout toko Anda. Memberikan pengalaman belanja yang lebih menyatu tanpa meninggalkan situs, namun membutuhkan **Client Key** yang valid.
- **Redirect (Hosted Page):** Pelanggan diarahkan sementara ke halaman pembayaran aman milik Midtrans, lalu dikembalikan ke toko setelah proses selesai. Lebih sederhana dan memiliki tingkat kompatibilitas tertinggi pada tema kustom atau browser tertentu.

> Metode pembayaran yang tampil (VA, E-Wallet, QRIS, Kartu, dll.) sepenuhnya sama di kedua mode dan diatur langsung dari **Midtrans Dashboard**.

---

## Mendaftarkan Payment Notification URL

Agar PrestaShop menerima pembaruan status pembayaran secara otomatis (terutama untuk pembayaran tertunda seperti Virtual Account dan Gerai Retail):

1. Salin **Payment Notification URL** dari halaman konfigurasi modul MidtransPay.
2. Masuk ke **Midtrans Dashboard** (pastikan sakelar *Sandbox/Production* di pojok kiri atas sesuai).
3. Buka menu **Settings** → **Configuration**.
4. Tempel URL tersebut pada kolom **Payment Notification URL**, lalu klik **Update**.
5. *(Opsional)* Isi juga **Finish Redirect URL**, **Unfinish Redirect URL**, dan **Error Redirect URL** pada menu **Settings** → **Snap Preferences** / **Payment**.

> **Catatan untuk `localhost`:** Server Midtrans tidak dapat mengirim *webhook* ke alamat lokal (`http://localhost/...`). Jika ingin menguji *webhook* di komputer lokal, gunakan *tunneling* seperti **ngrok** atau **Cloudflare Tunnel**, atau manfaatkan fitur pengecekan status manual/otomatis via API pada build komunitas.

---

## Pengaturan Mata Uang (IDR)

Midtrans hanya memproses transaksi dalam mata uang **Rupiah (IDR)**.
1. Pastikan mata uang **IDR** telah terpasang dan aktif di **International** → **Localization** → **Currencies**.
2. Buka **Payment** → **Preferences** di Back Office PrestaShop.
3. Pada bagian **Currency restrictions**, pastikan kotak centang **IDR** aktif untuk modul **MidtransPay**, lalu simpan.

---

## Cara Kerja & Siklus Pesanan

1. Di halaman checkout, pelanggan memilih **Pay with Midtrans** dan menekan tombol pemesanan.
2. Modul membuat permintaan token transaksi ke API Midtrans Snap.
3. Jendela pembayaran (*Popup* atau *Redirect*) terbuka dan pelanggan memilih metode pembayaran yang diinginkan.
4. Setelah pembayaran diproses:
   - **Pembayaran Berhasil (`capture` / `settlement`):** Status pesanan di PrestaShop berubah menjadi **Payment accepted** (Pembayaran diterima) dan siap diproses.
   - **Pembayaran Menunggu (`pending`):** Contohnya saat pelanggan baru mendapatkan nomor Virtual Account atau kode bayar minimarket. Status pesanan tercatat sebagai *Awaiting Midtrans payment* dan akan otomatis diperbarui setelah dana masuk melalui *Notification URL*.
   - **Pembayaran Gagal / Dibatalkan / Kedaluwarsa (`deny` / `cancel` / `expire`):** Status pesanan diperbarui menjadi dibatalkan/gagal sesuai respons Midtrans.

---

## Uji Coba (Sandbox) Sebelum Go-Live

1. Pastikan mode modul diatur ke **Sandbox** dan diisi dengan **Sandbox Server Key** & **Sandbox Client Key**.
2. Lakukan pemesanan produk percobaan di toko PrestaShop Anda dan pilih metode **Midtrans**.
3. Selesaikan simulasi pembayaran menggunakan **[Midtrans Payment Simulator](https://simulator.sandbox.midtrans.com/)** (mendukung simulasi Virtual Account, QRIS, GoPay, Kartu Kredit uji coba, dll.).
4. Periksa menu **Orders** di Back Office PrestaShop dan pastikan pesanan tercatat dengan nominal serta status yang sesuai.
5. Jika seluruh skenario berjalan lancar:
   - Ubah mode modul ke **Production**.
   - Ganti *Server Key* dan *Client Key* dengan kunci **Production**.
   - Daftarkan kembali **Payment Notification URL** pada dashboard **Production** Midtrans (pengaturan Sandbox dan Production terpisah).

---

## Uninstall

### Dari Back Office
Buka **Modules** → **Module Manager** → cari **MidtransPay** → klik panah bawah di sebelah tombol Configure → pilih **Uninstall**.

### Dari Command Line (CLI)
```bash
php bin/console prestashop:module uninstall midtranspay
php bin/console cache:clear
```

---

## Pertanyaan Umum & Kendala (Troubleshooting)

**1. Pilihan "Midtrans" tidak muncul di halaman checkout**
- Pastikan modul dalam status aktif (*Enabled*).
- Pastikan *Server Key* (dan *Client Key* untuk Popup) sudah diisi dan disimpan.
- Pastikan pelanggan berbelanja dalam mata uang **IDR** dan IDR sudah dicentang di **Payment** → **Preferences** → **Currency restrictions**.
- Pastikan total keranjang lebih dari `0`.

**2. Muncul error saat memulai pembayaran / gagal membuat Snap Token**
- Periksa kembali apakah **Server Key** cocok dengan mode (**Sandbox** vs **Production**).
- Pastikan tidak ada spasi berlebih di awal atau akhir saat menyalin kunci API.
- Cek log kesalahan di **Advanced Parameters** → **Logs** pada Back Office PrestaShop.

**3. Pembeli sudah membayar, tetapi status pesanan belum berubah**
- Untuk Virtual Account / transfer bank, pastikan **Payment Notification URL** sudah didaftarkan di Midtrans Dashboard dan toko Anda dapat diakses secara publik melalui **HTTPS** (bukan `localhost`).
- Periksa riwayat pengiriman *webhook* di **Midtrans Dashboard** → **Settings** → **Notification History** untuk melihat kode respons HTTP dari server Anda.

**4. Jendela Popup Snap tidak terbuka**
- Pastikan **Client Key** sudah diisi dengan benar sesuai mode aktif.
- Buka *Developer Tools* (F12) di browser → tab *Console* untuk memastikan skrip `snap.js` tidak diblokir oleh *AdBlocker* atau *Content Security Policy (CSP)*.
- Sebagai alternatif cepat, ubah *Display Mode* ke **Redirect**.

**5. Bagaimana cara melakukan Refund?**
- Saat ini proses *refund* dilakukan langsung melalui **Midtrans Dashboard**, kemudian perbarui status pesanan di Back Office PrestaShop secara manual. *(Integrasi tombol refund langsung dari Back Office masuk dalam rencana pengembangan komunitas).*

---

## Changelog

### `v2.8.1-base` (Rilis Awal Repositori Komunitas)
- **Baseline:** Inisialisasi repositori komunitas menggunakan kode sumber resmi terakhir dari `veritrans/SNAP-Prestashop` v2.8.1 (MIT License).
- **Kompatibilitas Baseline:** PrestaShop 1.6.x – 1.7.x (PHP 5.4+).
- **Dokumentasi:** Penambahan dokumentasi lengkap komunitas (`README.md`) dan atribusi lisensi (`LICENSE`).

> *Catatan: Pembaruan Build 1 untuk dukungan PrestaShop 8.x, 9.x, perbaikan keamanan, dan pembaruan UI akan dicatat pada rilis berikutnya.*

---

## Kontribusi & Komunitas

Proyek ini dikelola secara terbuka untuk seluruh mahasiswa, developer, dan pelaku UMKM pengguna PrestaShop.

- **Laporkan Bug / Kendala:** Buka [GitHub Issues](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/issues) dengan menyertakan versi PrestaShop, versi PHP, versi modul, langkah reproduksi, serta pesan error/tangkapan layar.
- **Diskusi & Usulan Fitur:** Gunakan tab [GitHub Discussions](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/discussions).
- **Kontribusi Kode:** *Fork* repositori ini, buat *branch* baru (`git checkout -b feat/nama-fitur`), lalu ajukan *Pull Request*.

---

## Disclaimer & Atribusi

- **Ketergantungan Layanan Pihak Ketiga:** Modul ini bergantung pada layanan *payment gateway* pihak ketiga, yaitu **Midtrans**. Pemrosesan pembayaran, biaya transaksi, pencairan dana, dan ketersediaan layanan sepenuhnya dikendalikan oleh Midtrans.
- **Non-Afiliasi:** Proyek komunitas ini **tidak berafiliasi secara resmi** dengan PT Midtrans maupun PrestaShop SA. Seluruh nama merek dan logo merupakan milik masing-masing pemegang hak cipta.
- **Atribusi:** Diadaptasi dan dikembangkan lebih lanjut dari basis kode *open-source* [veritrans/SNAP-Prestashop](https://github.com/veritrans/SNAP-Prestashop) di bawah lisensi MIT.

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**. Silakan lihat file [LICENSE](LICENSE) untuk informasi selengkapnya.