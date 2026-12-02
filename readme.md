<div align="center">

# Midtrans Pay for PrestaShop
### **PS Midtrans Community Edition** — Modern, Hardened & OTA-Ready Midtrans Snap Gateway

[![GitHub Release](https://img.shields.io/github/v/release/rizuku-v2/MidtransPay-For-Prestashop?style=flat-square&color=0284c7&label=Latest%20Release)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/latest)
[![PrestaShop 8.x](https://img.shields.io/badge/PrestaShop-8.0.0%20--%208.x%20(Stable)-059669?style=flat-square)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/tag/v2.1.6)
[![PrestaShop 1.7.x](https://img.shields.io/badge/PrestaShop-1.7.x%20(Legacy)-475569?style=flat-square)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/tag/v1.0.0)
[![PHP Support](https://img.shields.io/badge/PHP-7.2.5%20--%208.4-0f172a?style=flat-square)](https://www.php.net/)
[![Midtrans Access Keys](https://img.shields.io/badge/Midtrans-Access%20Keys%20Oct%202026-0d9488?style=flat-square)](https://docs.midtrans.com/)
[![GitHub Downloads](https://img.shields.io/github/downloads/rizuku-v2/MidtransPay-For-Prestashop/total?style=flat-square&color=d97706&label=Downloads)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

<br />

Modul *payment gateway* **Midtrans Snap** *open-source* edisi komunitas yang dibangun ulang secara menyeluruh untuk **PrestaShop 8.x** — dilengkapi **GitHub 1-Click OTA Updater**, **Transaction Ledger**, **Full & Partial Refund Back Office**, **Customer Resume Payment**, dan **Audit Keamanan 10 Putaran**.

<br />

<!-- Direct Download & Action Buttons -->
[![Download PS 8.x](https://img.shields.io/badge/DOWNLOAD%20PS%208.x-v2.1.6%20(.zip)-059669?style=for-the-badge&logo=prestashop&logoColor=white)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/download/v2.1.6/midtranspay-ps8.0.0-8.x-v2.1.6.zip)
[![Download PS 1.7.x](https://img.shields.io/badge/DOWNLOAD%20PS%201.7.x-v1.0.0%20(.zip)-334155?style=for-the-badge&logo=prestashop&logoColor=white)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/download/v1.0.0/midtranspay-ps1.7.0.0-1.7.8.11-v1.0.0.zip)
[![All Releases & Changelog](https://img.shields.io/badge/ALL%20RELEASES%20%26-CHANGELOG-0284c7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases)

[![Report Bug](https://img.shields.io/badge/Report%20Bug-GitHub%20Issues-be123c?style=flat-square&logo=github&logoColor=white)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/issues)
[![Discussions](https://img.shields.io/badge/Community-Discussions-0d9488?style=flat-square&logo=github&logoColor=white)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/discussions)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-10b981?style=flat-square)](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/pulls)

<br />

[Kompatibilitas](#-matriks-kompatibilitas--unduhan) &bull;
[Fitur Unggulan](#-fitur-unggulan-track-ps-8x) &bull;
[Arsitektur](#-arsitektur--siklus-transaksi) &bull;
[Instalasi & OTA](#-instalasi--upgrade-ota) &bull;
[Access Keys 2026](#-konfigurasi-midtrans-access-keys-oct-2026) &bull;
[Sandbox](#-panduan-uji-coba-sandbox) &bull;
[Troubleshooting](#-troubleshooting--faq) &bull;
[Changelog](#-changelog--riwayat-rilis) &bull;
[Tim & Kontributor](#-tim-maintainer--kontributor)

</div>

---

## Kenapa Edisi Komunitas Ini Dibangun?

Modul resmi Midtrans ([`veritrans/SNAP-Prestashop`](https://github.com/veritrans/SNAP-Prestashop) v2.8.1) berhenti dikembangkan di **PrestaShop 1.6 / 1.7 (PHP 5.4–7.4)** dan tidak kompatibel dengan arsitektur PrestaShop 8+, PHP 8.1–8.4, Smarty 4, maupun pembaruan **Midtrans Access Keys (28 Oktober 2026)**.

**Midtrans Pay Community Edition** hadir dari basis MIT tersebut dengan fokus penuh **mematangkan ekosistem PrestaShop 8.x terlebih dahulu** hingga benar-benar stabil di produksi — gratis, transparan, bebas tracker pihak ketiga, dan bisa diaudit sepenuhnya oleh developer, UMKM, maupun kebutuhan akademis.

---

## Matriks Kompatibilitas & Unduhan

Pilih paket `.zip` sesuai versi PrestaShop yang digunakan. Seluruh rilis menggunakan slug asli **`midtranspay`** dan mendukung pembaruan aman tanpa menghapus API Key.

| Track | Versi Rilis | PrestaShop Didukung | Versi PHP | Engine & Catatan | Status | Unduhan Langsung |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **PS 8.x *(Utama)*** | **`v2.1.6`** | **`8.0.0 – 8.99.99`** *(diaudit terhadap core `8.2.7`, `8.2.8`, `8.2.9`; siap `8.2.10+`)* | **`7.2.5 – 8.3`** *(siap PHP 8.4)* | Symfony 4.4, Smarty 4, OTA Updater, Ledger DB, Partial/Full Refund | **Active · Production Ready** | [**Download `v2.1.6`**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/download/v2.1.6/midtranspay-ps8.0.0-8.x-v2.1.6.zip) |
| **PS 1.7.x *(Legacy)*** | **`v1.0.0`** | `1.7.0.0 – 1.7.8.11` | `7.1.3 – 7.4` | Smarty 3.1.x (Classic Theme) | **Legacy Maintenance** | [**Download `v1.0.0`**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/download/v1.0.0/midtranspay-ps1.7.0.0-1.7.8.11-v1.0.0.zip) |
| **PS 9.x *(Next)*** | `v3.0.0` | `9.0.x – 9.2.x+` | `8.1 – 8.5` | Symfony 6.4, Twig, Hummingbird 2.x | *On Hold (Fokus PS 8.x)* | [Lihat Releases](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases) |

> **Aturan Semantic Versioning (SemVer):**
> - **PATCH (`v2.1.x`):** Perbaikan bug, *security hardening*, dan kompatibilitas tanpa *breaking change*.
> - **MINOR (`v2.2.0`):** Penambahan fitur baru yang tetap *backward-compatible* pada track PrestaShop 8.x.
> - **MAJOR (`v3.0.0`):** Migrasi arsitektur penuh khusus track PrestaShop 9.x.

---

## Fitur Unggulan (Track PS 8.x)

### 1. Kanal Pembayaran Lengkap via Midtrans Snap
Mendukung seluruh metode pembayaran aktif di akun Midtrans merchant:
- **QRIS:** Pembayaran instan QRIS (GoPay, ShopeePay, DANA, OVO, Mobile Banking).
- **Virtual Account & Bank Transfer:** BCA VA, Mandiri Bill Payment (`echannel`), BNI VA, BRI VA, Permata VA, CIMB, dan jaringan ATM Bersama/Prima/Alto *(termasuk opsi tombol VA terpisah)*.
- **E-Wallet & PayLater:** GoPay, ShopeePay, DANA, Kredivo, Akulaku.
- **Kartu Kredit / Debit:** Visa, Mastercard, JCB, Amex dengan 3D Secure (3DS), Save Card, Cicilan Online/Offline, MIGS Acquiring, dan Promo BIN.
- **Gerai Retail:** Indomaret & Alfamart.

### 2. GitHub Releases 1-Click OTA Updater & Changelog Viewer
- **Deteksi Rilis Otomatis (Track-Aware):** Terhubung langsung ke GitHub Releases dengan filter khusus track `v2.x` (tidak pernah salah menarik ZIP milik PS 1.7 atau PS 9) dan cache global 12 jam.
- **View Changelog Sebelum Update:** Baca catatan rilis Markdown lengkap (heading, daftar, tabel, blok kode) langsung di dalam modal Back Office sebelum menekan **Install**.
- **Update 1-Klik Aman:** Mengunduh ZIP lewat loop redirect HTTPS manual ramah `open_basedir`, batas anti *ZIP bomb* (`500` entri / `15 MB`), validasi `config.xml` (`LIBXML_NONET`), *pre-flight* `assertTargetWritable()`, *MySQL advisory lock*, eksekusi skrip `upgrade/` otomatis, serta auto-clear **Smarty + CCC (`Media::clearCache()`) + Hook + OPcache** — seluruh API Key tetap utuh.

### 3. Back Office Power Tools & Manajemen Pesanan Native PS 8
- **Kartu Transaksi di Detail Pesanan (`displayAdminOrderMain` + `actionAdminControllerSetMedia`):**
  - Menampilkan Midtrans Order ID, kanal bayar, Transaction ID, nomor VA / Biller Code, status FDS, waktu settlement/kedaluwarsa, serta subtotal refund.
  - **4 Aksi Langsung ke Midtrans Core API:** **Sync Status from Midtrans**, **Approve Challenge (FDS)**, **Expire / Cancel Pending**, dan **Full / Partial Refund Modal** (validasi nominal bulat IDR + alasan kustom).
- **Dashboard Konfigurasi Modern:**
  - **Readiness Checklist** 4 kartu (*Signature Secret Key*, *Server Key*, *Client Key / Snap UI*, *IDR Currency*).
  - Tabel **Recent Midtrans Transactions** (8 transaksi terakhir dengan tautan langsung ke detail pesanan).
  - Strip **Runtime Diagnostics** (`PHP`, `cURL TLS 1.2+`, `ZipArchive`, `Ledger DB`), **Test API Connection**, **Repair IDR Currency**, dan tombol **Clear Caches** 1-klik.
  - Modal konfirmasi & notifikasi *toast* bergaya **SweetAlert2** (100% *self-contained* tanpa CDN eksternal) serta proteksi anti-autofill browser pada field kunci API.

### 4. Pengalaman Belanja & *Customer Resume Payment*
- **Checkout Step 4 Bersih & Informatif:** Menampilkan atribusi resmi Midtrans (*GoTo Financial*), chip kanal pembayaran, dan badge **Sandbox Mode** di pojok kanan bawah (otomatis tersembunyi bersih pada mode **Production**).
- **Salin Kode VA / Pembayaran Instan (`Copy Code`):** Tersedia di layar *Snap Pending*, halaman *Order Confirmation* (`displayPaymentReturn`), *Order Detail* pelanggan login, dan *Guest Tracking* (`displayOrderDetail`).
- **Lanjutkan Pembayaran (*Resume Payment* & *Reopen Window*):** Pembeli login maupun tamu dapat membuka kembali sesi pembayaran Snap bertanda tangan **HMAC-SHA256** atau mengecek status pembayaran langsung tanpa perlu membuat pesanan ganda.

### 5. Arsitektur Keamanan & Hardening Produksi
- **Dedicated Transaction Ledger (`ps_midtranspay_transaction`):** Menyimpan `midtrans_order_id`, `snap_token`, `redirect_url`, VA/Biller Code, `gross_amount` awal (*immutable* terhadap perubahan kurs), dan `refunded_amount` — kebal perubahan `MT_ORDER_ID_PREFIX`.
- **Anti Race-Condition & DbCache Poisoning:** Menggunakan *MySQL advisory lock* terpadu per-pesanan dengan namespace database (`ord_<id>`) dan `$use_cache = false` di seluruh query baca/lock.
- **Zero-Trust Validation:** Verifikasi SHA-512 webhook (*timing-safe*), batas payload 64 KB (HTTP 413), validasi ulang via Midtrans Status API, proteksi *array-injection* (`getScalarParam`) & *JSON type-confusion*, 5/5 titik cURL terkunci HTTPS + TLS 1.2+ + `FOLLOWLOCATION = false`, serta dukungan **Maintenance Mode** & **Geolocation** pada endpoint webhook.
- **Siap Skala Besar:** Mendukung penuh **Multishop**, **Split-Order** (multi-kurir/multi-gudang), **Virtual Cart** (100% produk digital), dan `OrderCreationLock` PrestaShop 8.2.9+.

---

## Arsitektur & Siklus Transaksi

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Pembeli (Login / Tamu)
    participant PS as PrestaShop 8 (midtranspay)
    participant DB as MySQL Ledger & GET_LOCK
    participant MT as Midtrans Snap & Core API v2

    Customer->>PS: Checkout Step 4 -> Pilih Midtrans (POST + CSRF mt_token)
    PS->>PS: validateOrder() -> Status: Awaiting Midtrans payment
    PS->>MT: POST /snap/v1/transactions (TLS 1.2+, Sanitized Payload)
    MT-->>PS: snap_token & redirect_url
    PS->>DB: Simpan transaksi ke ps_midtranspay_transaction
    PS-->>Customer: Buka Snap Popup (snappay) atau Redirect ke Midtrans

    Customer->>MT: Bayar via QRIS / VA / E-Wallet / Kartu
    par Server-to-Server Webhook
        MT->>PS: POST /module/midtranspay/notification (SHA-512)
        PS->>PS: Verifikasi signature_key & ambil status dari Core API v2
        PS->>DB: SELECT GET_LOCK('mt_<db>_ord_<id>', 8)
        PS->>DB: Update ledger + OrderHistory + OrderPayment (Split-Order & Multishop safe)
        PS->>DB: SELECT RELEASE_LOCK(...)
        PS-->>MT: HTTP 200 OK
    and Browser Return
        MT-->>Customer: Redirect ke /module/midtranspay/success (HMAC ret_sig)
        Customer->>PS: Sinkronisasi status (dalam lock yang sama)
        PS-->>Customer: Order Confirmation / Order Detail / Guest Result
    end
```

---

## Persyaratan Sistem

| Komponen | Spesifikasi Minimum (Track PS 8.x) |
| :--- | :--- |
| **PrestaShop** | `8.0.0` – `8.99.99` *(direkomendasikan `8.2.8` / `8.2.9+`)* |
| **PHP** | `7.2.5` – `8.3.x` *(siap PHP 8.4)* |
| **Ekstensi PHP Wajib** | `curl` (TLS 1.2+), `json`, `openssl`, `mbstring`, `zip` *(untuk OTA)*, `simplexml` *(untuk verifikasi OTA)* |
| **Protokol** | **HTTPS Wajib** untuk Production & penerimaan Webhook; `localhost` HTTP didukung penuh untuk mode Sandbox |
| **Akun Midtrans** | Daftar gratis di [midtrans.com](https://midtrans.com/) (akses Sandbox langsung aktif) |
| **Mata Uang** | **IDR (Rupiah)** aktif *(atau fallback kurs konversi `MT_KURS` untuk toko non-IDR)* |

---

## Instalasi & Upgrade OTA

### Opsi 1 — Instalasi Baru lewat Back Office (Direkomendasikan)
1. Unduh file **`midtranspay-ps8.0.0-8.x-v2.1.6.zip`** melalui tombol [**Download PS 8.x**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/download/v2.1.6/midtranspay-ps8.0.0-8.x-v2.1.6.zip) di atas.
2. *(Khusus pengguna modul resmi lawas `v2.8.1`)* Uninstall versi `2.8.1` terlebih dahulu agar hook lama bersih.
3. Masuk ke **Back Office PrestaShop 8** → **Modules** → **Module Manager** → **Upload a module**.
4. Unggah file `.zip`, lalu klik **Configure**.

### Opsi 2 — Upgrade 1-Klik lewat GitHub OTA (Khusus Pengguna `v2.0.0+`)
1. Buka **Back Office PrestaShop 8** → **Konfigurasi Midtrans Pay**.
2. Pada kartu **GitHub OTA Updates**, klik **Check Updates**.
3. Klik **View Changelog** untuk meninjau daftar perubahan langsung dari GitHub Releases.
4. Klik **Install v2.x.x Now** lalu konfirmasi — seluruh file, skema database, hook, Smarty, CCC (`Media::clearCache()`), dan OPcache diperbarui otomatis **tanpa menghapus API Key**.

### Opsi 3 — Instalasi via CLI
```bash
unzip midtranspay-ps8.0.0-8.x-v2.1.6.zip -d /path/to/prestashop/modules/
php bin/console prestashop:module install midtranspay
php bin/console cache:clear
```

---

## Konfigurasi Midtrans Access Keys (Oct 2026)

Modul ini sudah mengikuti pembaruan arsitektur kredensial **Midtrans Access Keys (28 Oktober 2026)**.

1. Masuk ke **[Midtrans Dashboard](https://dashboard.midtrans.com/)** dan pastikan sakelar **Sandbox / Production** di pojok kiri atas sudah sesuai.
2. Buka **Settings** → **Access Keys** → **General Credentials** → **Payment**.
3. Salin dan masukkan kredensial berikut ke halaman **Configure Midtrans Pay**:

| Pengaturan | Wajib | Sumber & Keterangan |
| :--- | :---: | :--- |
| **Environment** | Ya | `Sandbox` untuk pengujian/lokal, `Production` untuk toko live. |
| **Signature Secret Key** | Ya | Wajib untuk verifikasi **SHA-512** webhook notifikasi Midtrans. |
| **Client Key** | Ya *(Popup)* | Format `Mid-client-...` (atau legacy `SB-Mid-client-...`). Wajib untuk mode **Snap Popup**. |
| **Server Key** | Ya | Klik **"Generate server key"** dengan izin **`Snap Checkout: Write`** dan **`Core API: Read/Write`**, lalu segera salin *(hanya ditampilkan sekali oleh Midtrans)*. |
| **Order ID Prefix** | Opsional | Contoh: `PS8-` atau `TOKO1-` untuk mencegah bentrok `order_id` antar toko yang berbagi 1 akun Sandbox. |
| **Snap Display Mode** | Tidak | **Popup** *(overlay di halaman toko)* atau **Redirect** *(halaman pembayaran Midtrans)*. |
| **Order Status Mapping** | Ya | Petakan status **Success**, **Pending / Challenge**, dan **Failure / Expired** (pastikan *Success* berbeda dari *Pending* dan *Failure*). |

4. Klik **Save Settings**, lalu tekan **Test API Connection** di bagian atas dashboard untuk memastikan autentikasi TLS 1.2+ ke Midtrans berhasil.
5. Jika kartu indikator **IDR Currency** bertanda *Needs Repair*, klik tombol **Repair IDR Currency** sekali.

### Daftarkan Webhook & Callback URLs
Salin URL yang tampil pada panel **Midtrans Dashboard Callback Endpoints** di konfigurasi modul, lalu tempelkan ke Midtrans Dashboard (**Settings → Payment / Configuration**):
- **Payment Notification URL:** `https://domainanda.com/module/midtranspay/notification`
- **Finish Redirect URL:** `https://domainanda.com/module/midtranspay/success`
- **Error Redirect URL:** `https://domainanda.com/module/midtranspay/failure`

> **Catatan `localhost`:** Server Midtrans tidak dapat mengirim webhook ke alamat lokal. Untuk menguji webhook di Laragon/XAMPP, gunakan *tunneling* (**Cloudflare Tunnel** atau **ngrok**), atau cukup gunakan tombol **Check Payment Status** / **Sync Status from Midtrans** yang langsung menarik status via API.

---

## Panduan Uji Coba (Sandbox)

1. Atur **Environment** ke **Sandbox** dan simpan kredensial Sandbox Anda.
2. Lakukan checkout produk uji di Front Office dan pilih **Online Payment via Midtrans**.
3. Selesaikan pembayaran menggunakan **[Midtrans Payment Simulator](https://simulator.sandbox.midtrans.com/)**:
   - **Virtual Account (BCA/BNI/BRI/Mandiri/Permata):** Salin kode VA dari popup Snap atau halaman Detail Pesanan, lalu masukkan ke menu *Virtual Account* di Simulator.
   - **QRIS Sandbox:** Klik tombol **Download QRIS** pada popup Snap lalu **upload file gambar PNG** tersebut ke menu *QRIS* di Simulator *(lebih stabil dibanding menyalin URL gambar `merchants-app.sbx.midtrans.com`)*, dan gunakan nominal percobaan di bawah **Rp 500.000** agar tidak terkena batas saldo simulasi Sandbox.
4. Uji panel **Back Office Order Detail** (**Penjualan → Pesanan → Detail**): coba klik **Sync Status from Midtrans**, **Expire Pending**, atau modal **Full / Partial Refund**.
5. Sebelum *Go-Live*: ubah ke **Production**, masukkan Access Keys Production, daftarkan ulang *Notification URL* di Dashboard Production, dan klik **Test API Connection**.

---

## Troubleshooting & FAQ

<details>
<summary><strong>1. Pilihan Midtrans tidak muncul di Step 4 Checkout</strong></summary>

- Pastikan modul aktif (*Enabled*) serta **Server Key** (dan **Client Key** jika memakai Popup) sudah tersimpan.
- Pastikan mata uang **IDR** aktif dan dicentang untuk `midtranspay` — atau klik tombol **Repair IDR Currency** di halaman konfigurasi modul.
- Pastikan total keranjang lebih besar dari `0`.
</details>

<details>
<summary><strong>2. QRIS di Midtrans Payment Simulator muncul <code>Transaction is unsuccessful.</code></strong></summary>

- Pastikan Anda menggunakan tombol **Download QRIS** dari popup Snap lalu **upload file PNG** ke Simulator (jangan *Copy image address* karena domain baru `merchants-app.sbx.midtrans.com` sering ditolak kolom URL Simulator).
- Gunakan nominal transaksi percobaan yang wajar (mis. `< Rp 500.000`) karena simulasi GoPay/QRIS Sandbox memiliki batas maksimal nominal uji.
</details>

<details>
<summary><strong>3. Error <code>Cannot rename ...\var\cache\prod\translations\cat*.tmp</code> di Windows / Laragon</strong></summary>

- Ini bukan bug modul, melainkan konflik *file-locking* Windows NTFS + Windows Defender saat Symfony menyusun ulang katalog terjemahan.
- **Solusi permanen:** Hentikan Laragon → hapus folder `var/cache/prod` → tambahkan folder `var/cache` ke **Windows Security Exclusions** → nyalakan ulang Laragon dan tunggu loading Back Office selesai penuh satu kali.
</details>

<details>
<summary><strong>4. Pembeli sudah membayar VA, tetapi status pesanan di toko lokal belum berubah</strong></summary>

- Webhook Midtrans hanya bisa menjangkau domain publik **HTTPS**. Di `localhost`, klik tombol **Check Payment Status** di halaman *Order Detail* pelanggan atau tombol **Sync Status from Midtrans** di Detail Pesanan Back Office.
- Di server produksi, cek riwayat webhook pada **Midtrans Dashboard → Settings → Notification History** dan pastikan **Signature Secret Key** cocok.
</details>

<details>
<summary><strong>5. Tampilan Checkout CSS lama nyangkut setelah update manual / CCC aktif</strong></summary>

- Mulai `v2.0.2+`, OTA update dan skrip `upgrade/` sudah otomatis menjalankan `Media::clearCache()` (CCC) dan menambahkan query `?v=<filemtime>` pada `midtrans_front.css`. Jika perlu membersihkan paksa kapan saja, cukup klik tombol **Clear Caches** 1-klik di hero banner konfigurasi modul.
</details>

<details>
<summary><strong>6. Cara melakukan Full Refund atau Partial Refund</strong></summary>

- Buka **Penjualan → Pesanan → Detail Pesanan** di Back Office PrestaShop 8.
- Pada kartu **Midtrans Pay**, klik tombol **Refund via Midtrans**, pilih **Full Refund** atau **Partial Refund** (masukkan angka bulat IDR + alasan opsional), lalu konfirmasi.
- *Catatan:* Metode yang mendukung direct refund via API Midtrans mengikuti kebijakan kanal Midtrans (Credit Card, GoPay, ShopeePay, QRIS, DANA, Kredivo, Akulaku).
</details>

---

## Changelog & Riwayat Rilis

Seluruh riwayat pembaruan lengkap per versi — mulai dari rilis awal hingga patch hardening terbaru — tersedia langsung pada halaman **GitHub Releases** (dan juga dapat dilihat langsung dari dalam Back Office melalui tombol **View Changelog**):

| Tautan Cepat | Keterangan |
| :--- | :--- |
| [**Latest Release (`v2.1.6`)**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/latest) | Rilis stabil terbaru PrestaShop 8.x beserta catatan lengkap & aset `.zip` |
| [**Semua Rilis & Changelog Lengkap**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases) | Arsip lengkap seluruh changelog track `v2.x` (PS 8.x) dan `v1.x` (PS 1.7.x) |
| [**File `CHANGELOG.md` di Dalam Paket**](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/releases/tag/v2.1.6) | Ringkasan kumulatif perubahan yang ikut dibundel di dalam modul |

---

## Tim Maintainer & Kontributor

Proyek ini dikembangkan dan dipelihara bersama oleh tim **PS Midtrans Community**:

<div align="center">

| [<img src="https://github.com/rizuku-v2.png?size=84" width="76" style="border-radius:50%;" alt="rizuku-v2"/><br /><sub><b>RizukiDesz</b><br /></sub>](https://github.com/rizuku-v2) | [<img src="https://github.com/ISALL27.png?size=84" width="76" style="border-radius:50%;" alt="ISALL27"/><br /><sub><b>ISALL27</b><br /></sub>](https://github.com/ISALL27) | [<img src="https://github.com/sautss.png?size=84" width="76" style="border-radius:50%;" alt="sautss"/><br /><sub><b>sautss</b><br /></sub>](https://github.com/sautss) | [<img src="https://github.com/xxmobaanalogmlxx.png?size=84" width="76" style="border-radius:50%;" alt="xxmobaanalogmlxx"/><br /><sub><b>xxmobaanalogmlxx</b><br /></sub>](https://github.com/xxmobaanalogmlxx) | <img src="https://github.com/identicons/zayyandgp.png" width="76" style="border-radius:50%;" alt="Zayyan"/><br /><sub><b>Zayyan D. G. P.</b><br /></sub> |
| :---: | :---: | :---: | :---: | :---: |
| **Lead Maintainer** | **Maintainer / Contributor** | **Maintainer / Contributor** | **Maintainer / Contributor** | **Contributor** |

</div>

> **Catatan:** Avatar dan tautan profil GitHub otomatis tersinkronisasi dari GitHub. Untuk kontributor yang masih menunggu aktivasi akun/undangan GitHub, alamat email pribadi sengaja tidak ditampilkan demi privasi publik.

---

## Kontribusi & Komunitas

Kontribusi sangat terbuka untuk developer, mahasiswa, maupun pelaku UMKM pengguna PrestaShop:

- **Laporkan Bug:** Buka [GitHub Issues](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/issues) dengan menyertakan versi PrestaShop, versi PHP, versi modul, langkah reproduksi, dan log/tangkapan layar.
- **Diskusi & Ide Fitur:** Sampaikan di [GitHub Discussions](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/discussions).
- **Pull Request:** *Fork* repositori → buat branch (`git checkout -b feat/nama-fitur`) → ajukan [Pull Request](https://github.com/rizuku-v2/MidtransPay-For-Prestashop/pulls).

---

## Disclaimer, Atribusi & Lisensi

- **Maintainer & Community Lead:** Dikembangkan dan dipelihara oleh **[RizukiDesz](https://www.rizuku.my.id/)** bersama **PS Midtrans Community**.
- **Atribusi Kode Sumber:** Diadaptasi dan dikembangkan lebih lanjut dari fondasi *open-source* [`veritrans/SNAP-Prestashop`](https://github.com/veritrans/SNAP-Prestashop) di bawah **MIT License**.
- **Non-Afiliasi:** Proyek komunitas ini tidak berafiliasi secara resmi dengan PT Midtrans (GoTo Financial) maupun PrestaShop SA. Seluruh merek dagang dan logo merupakan hak milik pemegang masing-masing.
- **Lisensi:** Dirilis di bawah [**MIT License**](LICENSE) — bebas digunakan untuk proyek personal, akademis, maupun komersial.
