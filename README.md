# MikhMon Agent System

[![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue.svg)](https://www.php.net/)
[![License](https://img.shields.io/github/license/yusufdt/mikhmon-agent)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/yusufdt/mikhmon-agent)](https://github.com/yusufdt/mikhmon-agent/stargazers)

**MikhMon Agent System** adalah aplikasi web berbasis PHP untuk manajemen penjualan voucher WiFi MikroTik Hotspot dengan sistem **agent/reseller**, **billing pelanggan**, **payment gateway**, serta integrasi **WhatsApp/Telegram** dan modul pendukung (GenieACS, Digiflazz).

> Project ini merupakan pengembangan lanjutan dari [MikhMon V3](https://github.com/laksa19/mikhmonv3) dengan penambahan fitur bisnis dan operasional.

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Screenshot](#screenshot)
- [Arsitektur & Struktur Folder](#arsitektur--struktur-folder)
- [Prasyarat](#prasyarat)
- [Instalasi Cepat (Production)](#instalasi-cepat-production)
- [Instalasi dengan Docker (Opsional)](#instalasi-dengan-docker-opsional)
- [Konfigurasi MikroTik](#konfigurasi-mikrotik)
- [Setup Cron Billing (Wajib untuk Billing)](#setup-cron-billing-wajib-untuk-billing)
- [Konfigurasi Modul Tambahan](#konfigurasi-modul-tambahan)
- [Akun & URL Penting](#akun--url-penting)
- [Update Aplikasi](#update-aplikasi)
- [Keamanan](#keamanan)
- [Troubleshooting](#troubleshooting)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

---

## Fitur Utama

### Agent / Reseller
- Multi agent dengan harga per profile
- Saldo agent, riwayat transaksi, dan komisi
- Topup saldo agent (manual / payment gateway)
- Cetak voucher (thermal & normal)

### Voucher & Hotspot MikroTik
- Generate voucher otomatis (sinkron ke MikroTik)
- Manajemen profile hotspot
- Tracking status voucher (active/used/expired)
- Dukungan multi-router/session MikroTik

### Public Order
- Landing page order voucher per agent: `public/index.php?agent=AG001`
- Link order dapat dibagikan ke pelanggan

### Billing & Pelanggan
- Manajemen pelanggan, profil billing, invoice, dan pembayaran
- Portal pelanggan (login OTP) untuk cek/tagihan
- Isolasi/reconnect otomatis via cron (sesuai konfigurasi)

### Payment Gateway
- Integrasi gateway (contoh: Tripay/Xendit/Duitku, tergantung konfigurasi)
- Callback/notifikasi pembayaran

### Integrasi
- **WhatsApp**: webhook/notifikasi (Fonnte/Wablas/WooWA/MPWA sesuai konfigurasi)
- **Telegram Bot**: webhook & notifikasi
- **GenieACS**: manajemen ONU/ONT (opsional)
- **Digiflazz**: produk digital/pulsa (opsional)

---

## Screenshot

### Dashboard Agent
![Dashboard Agent](img/agent_dashboard.png)

### Generate Voucher
![Generate Voucher](img/generate_voucher.png)

### Monitoring GenieACS
![GenieACS](img/genieacs.png)

### Laporan Penjualan
![Laporan](img/laporan.png)

### Admin Panel
![Admin Panel](img/admin_panel.png)

### Public Order Page
![Public Order](img/public_order.png)

---

## Arsitektur & Struktur Folder

Struktur utama (ringkas):

```text
.
├── admin.php                 # Entry/login admin (MikhMon)
├── install.php               # Installer (hapus setelah selesai)
├── update.php                # Auto-update dari GitHub (admin only)
├── agent/                    # Panel agent
├── agent-admin/              # Admin untuk modul agent
├── api/                      # API & webhook (payment, whatsapp, telegram, dsb)
├── billing/                  # Modul billing
├── cron/                     # Cron job (billing, dsb)
├── dashboard/                # Dashboard
├── database/                 # SQL schema/seed
├── docs/                     # Dokumentasi pendukung
├── genieacs/                 # Integrasi GenieACS
├── include/                  # Config & library inti
├── public/                   # Halaman publik (order/portal pelanggan)
├── settings/                 # Halaman pengaturan
└── docker-compose.yml        # Contoh stack docker (opsional)
```

File konfigurasi penting:
- `include/config.php` : konfigurasi session/router MikhMon (dibuat/diubah via aplikasi, **jangan commit**)
- `include/db_config.php` : konfigurasi database (dibuat saat instalasi, **jangan commit**)
- `include/db_config.example.php` : contoh konfigurasi database

---

## Prasyarat

- **PHP 7.4+** (disarankan PHP 8.x, pastikan kompatibel dengan environment Anda)
- Ekstensi PHP: `pdo_mysql`, `curl`, `mbstring`, `json`, `openssl`, `zip`, `xml`
- **MySQL 5.7+** / **MariaDB 10.3+**
- Web server: Apache/Nginx
- Akses ke MikroTik RouterOS API (umumnya port `8728`, atau `8729` untuk API-SSL)
- (Untuk billing/otomasi) akses cron di server

---

## Instalasi Cepat (Production)

### 1. Clone / Upload Source

```bash
git clone https://github.com/yusufdt/mikhmon-agent.git
cd mikhmon-agent
```

Atau download ZIP dari repository ini lalu ekstrak ke document root web server (mis. `public_html`, `/var/www/html/mikhmon-agent`).

### 2. Siapkan Database

Buat database kosong:

```sql
CREATE DATABASE mikhmon_agent CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Catat: `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`.

### 3. Set Permission (Linux)

Pastikan web server bisa menulis ke folder yang dibutuhkan:

```bash
# sesuaikan user web server (www-data/apache/nginx)
chown -R www-data:www-data /path/to/mikhmon-agent
find /path/to/mikhmon-agent -type d -exec chmod 755 {} \;
find /path/to/mikhmon-agent -type f -exec chmod 644 {} \;
chmod 775 cache backups logs
```

### 4. Jalankan Installer

Buka di browser:

```text
http://domain-anda/install.php
```

Langkah di wizard:
1. Isi konfigurasi database (`DB Host`, `DB User`, `DB Password`, `DB Name`) lalu simpan.
2. Jalankan instalasi sampai muncul status selesai.
3. **Hapus `install.php`** setelah instalasi berhasil (wajib demi keamanan).

> Jika butuh instalasi/repair struktur DB secara manual, lihat: [`docs/DATABASE_SETUP.md`](docs/DATABASE_SETUP.md).

### 5. Login Admin & Selesaikan Pengaturan Awal

- Buka: `http://domain-anda/admin.php?id=login`
- Login dengan akun default MikhMon (jika belum diubah): **user** `mikhmon`, **password** `1234`
- Segera ganti password admin setelah login.
- Tambahkan/set session MikroTik (nama router, host, user, password API) melalui menu Settings.

### 6. (Opsional) Konfigurasi Database Manual

Jika tidak memakai installer, salin contoh config dan isi kredensial:

```bash
cp include/db_config.example.php include/db_config.php
```

Lalu edit `include/db_config.php` sesuai environment Anda.

---

## Instalasi dengan Docker (Opsional)

Repo ini menyertakan contoh `docker-compose.yml` (PHP-FPM + Nginx + RouterOS dummy untuk testing). Ini **contoh** dan mungkin perlu penyesuaian untuk production.

```bash
docker compose up -d
```

Akses (default contoh): `http://localhost:8080/`

Catatan:
- Sesuaikan mount/permission volume agar PHP bisa menulis ke `cache/`, `backups/`, `logs/`.
- Untuk production, gunakan konfigurasi Nginx/PHP-FPM dan manajemen secret yang sesuai.

---

## Konfigurasi MikroTik

Agar fitur voucher berjalan, pastikan:
1. API MikroTik aktif (IP > Services > `api` / `api-ssl`).
2. User MikroTik punya hak akses yang cukup untuk manage hotspot/user profile.
3. Router dapat diakses dari server aplikasi (firewall/port dibuka).
4. Di aplikasi, tambahkan session router pada menu Settings dan jadikan session aktif.

Contoh pengecekan port dari server:

```bash
nc -zv <IP_MIKROTIK> 8728
```

---

## Setup Cron Billing (Wajib untuk Billing)

Modul billing membutuhkan cron untuk generate invoice, reminder, isolasi, dsb.

1. Cek path/command yang sesuai di server Anda:

```text
http://domain-anda/check_cron_path.php
```

2. Tambahkan cron job (contoh, jalankan tiap jam):

```bash
0 * * * * /usr/bin/php /path/to/mikhmon-agent/cron/billing_cron.php >/dev/null 2>&1
```

Sesuaikan path PHP dan path project dengan environment server.

---

## Konfigurasi Modul Tambahan

### WhatsApp
- Siapkan provider (mis. Fonnte/Wablas/WooWA/MPWA) dan token.
- Konfigurasi melalui menu Settings (atau file/halaman konfigurasi WhatsApp di `settings/`).

### Telegram Bot
1. Buat bot via [@BotFather](https://t.me/BotFather) dan ambil token.
2. Isi konfigurasi di menu Settings/Telegram.
3. Set webhook ke:
   ```text
   https://domain-anda/api/telegram_webhook.php
   ```

### Payment Gateway
- Daftar di provider (Tripay/Xendit/Duitku, dll) dan ambil API key/credential.
- Konfigurasi di: `http://domain-anda/agent-admin/payment_gateway_config.php`
- Pastikan URL callback/webhook pada provider mengarah ke endpoint API aplikasi (lihat folder `api/`).

### GenieACS (Opsional)
- Jalankan GenieACS terpisah.
- Salin `genieacs/config.example.php` menjadi `genieacs/config.php` lalu isi host/port/username/password server GenieACS Anda (`genieacs/config.php` tidak ikut di-commit demi keamanan).
- Isi URL/username/password GenieACS di pengaturan billing/GenieACS aplikasi.

### Digiflazz (Opsional)
- Isi username & API key Digiflazz.
- Aktifkan `digiflazz_enabled` di pengaturan agent.

---

## Akun & URL Penting

| Kegunaan | URL |
|---|---|
| Login Admin | `http://domain-anda/admin.php?id=login` |
| Panel Agent | `http://domain-anda/agent/index.php` |
| Admin Agent | `http://domain-anda/agent-admin/` |
| Public Order | `http://domain-anda/public/index.php?agent=AG001` |
| Portal Billing Pelanggan | `http://domain-anda/public/billing_login.php` |
| Cek Cron Path | `http://domain-anda/check_cron_path.php` |

> Ganti `AG001` dengan kode agent yang valid.

---

## Update Aplikasi

### Manual (disarankan, aman untuk config)

```bash
cd /path/to/mikhmon-agent
git pull origin main
```

Pastikan file berikut **tidak tertimpa** di server (sudah di-ignore):
- `include/db_config.php`
- `include/config.php`

### Auto-Update (via web, admin only)
- Fitur: `http://domain-anda/update.php`
- Repo update mengikuti konstanta `GITHUB_REPO` di `update.php` (sudah diarahkan ke repo ini).
- Auto-update akan melewati file config sensitif, tetapi tetap **disarankan backup dulu**.

---

## Keamanan

- **Hapus `install.php`** setelah instalasi.
- Ganti password default admin (`mikhmon/1234`).
- Jangan commit `include/db_config.php` dan `include/config.php` (sudah ada di `.gitignore`).
- Gunakan HTTPS untuk domain production (terutama webhook/payment/portal).
- Batasi akses ke panel admin/agent-admin dengan firewall/allowlist bila memungkinkan.
- Simpan token/API key (WhatsApp, Telegram, Payment Gateway, Digiflazz) secara rahasia.
- Jika token/credential pernah terekspos, segera **revoke/rotate**.

---

## Troubleshooting

- **Tidak bisa konek DB**: cek `include/db_config.php`, pastikan database/user benar dan ekstensi `pdo_mysql` aktif.
- **Tidak bisa konek MikroTik**: cek IP/port API (8728), user API, firewall router, dan session aktif di Settings.
- **Voucher tidak masuk ke MikroTik**: pastikan profile hotspot ada di MikroTik dan nama profile cocok.
- **Cron billing tidak jalan**: cek command di `check_cron_path.php`, permission file, dan log cron server.
- **Webhook (WhatsApp/Telegram/Payment) gagal**: pastikan URL publik pakai HTTPS, endpoint bisa diakses dari internet, dan token/signature sesuai.
- **Error setelah update**: restore dari backup, lalu jalankan perbaikan struktur DB sesuai `docs/DATABASE_SETUP.md`.

---

## Kontribusi

Pull request dan issue sangat diterima.
1. Fork repo ini
2. Buat branch fitur: `git checkout -b fitur/nama-fitur`
3. Commit perubahan
4. Push dan buka Pull Request

---

## Lisensi

Lihat file [LICENSE](LICENSE).

**Repository:** https://github.com/yusufdt/mikhmon-agent
