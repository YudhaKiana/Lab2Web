# Laporan Praktikum Pemrograman Web — Lab10Web

**Praktikum 10, 11, dan 12: PHP OOP, Autentikasi & Session, serta REST API dengan Fetch/AJAX**

| | |
|---|---|
| **Nama** | _Yudha Eka P_ |
| **NIM** | _312210362_ |
| **Kelas** | _I251C_ |
| **Mata Kuliah** | Pemrograman Web |
| **Dosen Pengampu** | _Agung Nugroho_ |

---

## Daftar Isi
1. [Deskripsi Proyek](#1-deskripsi-proyek)
2. [Tujuan](#2-tujuan)
3. [Teknologi](#3-teknologi)
4. [Struktur Folder](#4-struktur-folder)
5. [Instalasi dan Cara Menjalankan](#5-instalasi-dan-cara-menjalankan)
6. [Praktikum 10 — PHP OOP dan Modularisasi](#6-praktikum-10--php-oop-dan-modularisasi)
7. [Praktikum 11 — Autentikasi dan Session](#7-praktikum-11--autentikasi-dan-session)
8. [Praktikum 12 — REST API dan Fetch/AJAX](#8-praktikum-12--rest-api-dan-fetchajax)
9. [Skenario Pengujian](#9-skenario-pengujian)
10. [Kendala dan Solusi](#10-kendala-dan-solusi)
11. [Kesimpulan](#11-kesimpulan)

---

## 1. Deskripsi Proyek

Lab10Web adalah satu aplikasi web yang dikembangkan bertahap melalui tiga modul praktikum. Praktikum 11 dan 12 melanjutkan *base project* dari Praktikum 10, sehingga hasil akhirnya berupa satu aplikasi manajemen artikel yang memiliki:

- **Modul 10** — CRUD artikel berbasis OOP (class `Database` dan `Form`), konfigurasi terpisah, template, *front controller*, whitelist routing, `.htaccess`, dan halaman 404.
- **Modul 11** — registrasi, *password hashing*, login/logout, session, dashboard, profil, proteksi route, dan role admin.
- **Modul 12** — endpoint JSON (GET/POST/PUT/PATCH/DELETE), konsumsi API dengan Fetch/AJAX, validasi input, status HTTP yang sesuai, serta autentikasi dan CSRF untuk request tulis.

## 2. Tujuan

1. Memahami konsep class, object, constructor, dan method pada PHP OOP.
2. Menerapkan pemisahan tanggung jawab (konfigurasi, class, template, module).
3. Mengimplementasikan autentikasi yang aman menggunakan `password_hash()` dan session.
4. Membatasi akses halaman berdasarkan status login dan role.
5. Membuat REST API sederhana dan mengonsumsinya dengan Fetch tanpa reload halaman.

## 3. Teknologi

| Komponen | Keterangan |
|---|---|
| Bahasa | PHP 8 (memakai tipe `never` dan *typed properties*) |
| Database | MySQL / MariaDB (ekstensi `mysqli`, *prepared statement*) |
| Web server | Apache (XAMPP) dengan `mod_rewrite` |
| Frontend | HTML, CSS, JavaScript (Fetch API) |
| Alat bantu | phpMyAdmin, Browser DevTools |

## 4. Struktur Folder

```
Lab10Web/
├── index.php              # Front controller + routing + proteksi route
├── config.php             # Konfigurasi database dan BASE_URL
├── database.sql           # Skema database (users, artikel)
├── .htaccess              # URL rewrite ke index.php
├── class/
│   ├── Database.php       # Akses database (prepared statement)
│   ├── Form.php           # Pembuat form dinamis
│   ├── Auth.php           # Cek login dan role
│   └── helpers.php        # e(), url(), fungsi CSRF
├── latihan_oop/
│   └── mobil.php          # Latihan class Mobil
├── api/
│   └── artikel.php        # Endpoint JSON
├── template/              # header, sidebar, footer
├── module/
│   ├── artikel/           # index, tambah, ubah, hapus, api-demo
│   ├── auth/              # register, login, logout
│   ├── dashboard/         # dashboard
│   ├── profil/            # profil
│   └── admin/             # kelola (khusus admin)
└── assets/
    ├── css/style.css
    └── js/artikel-api.js  # Fetch/AJAX
```
## 5. Instalasi dan Cara Menjalankan

1. Salin folder `Lab10Web` ke `C:\xampp\htdocs\`.
2. Jalankan **Apache** dan **MySQL** dari XAMPP Control Panel.
3. Buka phpMyAdmin, lalu impor `database.sql` (otomatis membuat database `lab10web`).
4. Periksa `config.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'lab10web');
   define('BASE_URL', '/Lab10Web');
   ```
5. Pastikan `mod_rewrite` aktif dan `AllowOverride All` diatur (`.htaccess` memakai `RewriteBase /Lab10Web/`).
6. Buka `http://localhost/Lab10Web/artikel/index`.

**Membuat akun admin** — registrasi publik selalu berperan `user`. Ubah role lewat phpMyAdmin, lalu logout dan login ulang agar role baru masuk ke session:

```sql
UPDATE users SET role='admin' WHERE email='email-akun-anda@example.com';
```

---

## 6. Praktikum 10 — PHP OOP dan Modularisasi

### 6.1 Latihan class `Mobil`
File: `latihan_oop/mobil.php`. Class memiliki properti `warna`, `merk`, `harga` (private), *constructor* dengan nilai default, method `gantiWarna()`, dan `tampilkanInfo()`. Dua object dibuat (`$mobilA` dengan nilai default dan `$mobilB` dengan nilai khusus) untuk menunjukkan bahwa tiap object memiliki *state* sendiri. Akses melalui `http://localhost/Lab10Web/latihan_oop/mobil.php`.

### 6.2 Class `Database`
File: `class/Database.php`. Seluruh query dibungkus dalam method sehingga halaman tidak menulis SQL langsung.

| Method | Fungsi |
|---|---|
| `allArticles()` | Mengambil semua artikel (terbaru dulu) |
| `getArticle($id)` | Mengambil satu artikel |
| `createArticle(...)` | Menambah artikel, mengembalikan ID baru |
| `updateArticle(...)` | Memperbarui artikel |
| `deleteArticle($id)` | Menghapus artikel |
| `findUserByEmail($email)` | Mencari user (untuk login/registrasi) |
| `registerUser(...)` | Menyimpan user baru dengan role `user` |

Semua query memakai ***prepared statement*** (`bind_param`) untuk mencegah SQL Injection, dan `mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT)` agar error koneksi/query berupa exception yang dapat ditangani.

### 6.3 Class `Form`
File: `class/Form.php`. Membuat form HTML secara dinamis lewat `addField()`, `addHidden()`, dan `displayForm()`. Tipe field dibatasi whitelist (`text`, `email`, `password`, `date`, `textarea`, `select`) dan semua output di-*escape* dengan `htmlspecialchars` untuk mencegah XSS. Dipakai pada halaman tambah dan ubah artikel.

### 6.4 CRUD Artikel
| Operasi | Route | Keterangan |
|---|---|---|
| Read | `/artikel/index` | Publik |
| Create | `/artikel/tambah` | Login, validasi judul & isi, status hanya `Draft`/`Terbit` |
| Update | `/artikel/ubah?id=N` | Login, 404 jika ID tidak ditemukan |
| Delete | `/artikel/hapus` | Login, **hanya POST** + token CSRF |


### 6.5 Front Controller, Routing, dan Template
- `index.php` menerima semua request (diarahkan oleh `.htaccess`) dan memetakan URL `modul/aksi` ke file melalui **array whitelist `$routes`**. URL yang tidak terdaftar tidak pernah di-*include* dan menampilkan **404**.
- Tampilan dipisah menjadi `template/header.php`, `sidebar.php`, dan `footer.php`.
- `config.php` memisahkan konfigurasi database dan `BASE_URL` dari logika aplikasi.

---

## 7. Praktikum 11 — Autentikasi dan Session

### 7.1 Tabel `users`
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL DEFAULT 'user',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.2 Registrasi (`/auth/register`)
Validasi berlapis: nama tidak kosong, email valid (`FILTER_VALIDATE_EMAIL`), password minimal 8 karakter, konfirmasi password cocok, dan email belum terdaftar. Password disimpan sebagai hash dengan `password_hash($pw, PASSWORD_DEFAULT)`, bukan teks asli. Role selalu `user` agar pengguna tidak bisa mendaftar sebagai admin.

### 7.3 Login dan Logout
- Login memverifikasi dengan `password_verify()`. Pesan error sengaja generik ("Email atau password tidak sesuai") agar tidak membocorkan email mana yang terdaftar.
- Setelah berhasil, `session_regenerate_id(true)` dipanggil untuk mencegah *session fixation*, lalu data `id`, `nama`, `email`, `role` disimpan di `$_SESSION['user']`.
- Logout hanya menerima **POST dengan token CSRF**, mengosongkan session, menghapus cookie, dan `session_destroy()`.
- Cookie session dikonfigurasi `httponly`, `samesite=Lax`, dan `secure` saat HTTPS.


### 7.4 Proteksi Route dan Role
Class `Auth` menyediakan `check()`, `requireLogin()`, dan `requireRole()`.

| Route | Akses | Jika tidak memenuhi |
|---|---|---|
| `/artikel/tambah`, `/ubah`, `/hapus` | Login | Redirect ke `/auth/login` |
| `/dashboard/index`, `/profil/index` | Login | Redirect ke `/auth/login` |
| `/admin/kelola` | Role `admin` | **403** |

Menu sidebar juga menyesuaikan status login dan role.


### 7.5 Proteksi CSRF pada Form
Helper `csrf_token()`, `csrf_field()`, dan `verify_csrf()` (memakai `hash_equals`) dipasang pada form login, registrasi, tambah, ubah, hapus, dan logout.

---

## 8. Praktikum 12 — REST API dan Fetch/AJAX

### 8.1 Endpoint
`/api/artikel.php` mengembalikan JSON (`Content-Type: application/json`).

| Method | URL | Fungsi | Auth | Status sukses |
|---|---|---|---|---|
| GET | `/api/artikel.php` | Daftar artikel | Tidak | 200 |
| POST | `/api/artikel.php` | Tambah artikel | Login + CSRF | 201 |
| PUT | `/api/artikel.php?id=1` | Ganti data artikel | Login + CSRF | 200 |
| PATCH | `/api/artikel.php?id=1` | Ubah sebagian field | Login + CSRF | 200 |
| DELETE | `/api/artikel.php?id=1` | Hapus artikel | Login + CSRF | 200 |

Request tulis wajib menyertakan header `X-CSRF-Token` berisi token session.

### 8.2 Kode Status HTTP

| Kode | Kondisi |
|---|---|
| 200 / 201 | Berhasil / berhasil dibuat |
| 400 | Judul/isi kosong, status tidak valid, atau ID tidak valid |
| 401 | Belum login |
| 403 | Token CSRF tidak valid |
| 404 | Artikel tidak ditemukan |
| 405 | Method tidak didukung |
| 500 | Kesalahan server (detail dicatat ke `error_log`, pesan ke klien dibuat generik) |

### 8.3 Contoh Request dan Response

**GET**
```json
{"success":true,"data":[{"id":1,"judul":"Contoh","kategori":"Umum","status":"Draft","tag":"","isi":"Isi artikel","created_at":"2026-12-14 08:00:00"}]}
```

**POST** — body `{"judul":"Artikel Baru","isi":"Isi artikel"}`
```json
{"success":true,"message":"Artikel berhasil ditambahkan.","id":2}
```

**POST tanpa login (401)**
```json
{"success":false,"message":"Silakan login terlebih dahulu."}
```

### 8.4 Fetch/AJAX
Halaman `/artikel/api-demo` memakai `assets/js/artikel-api.js`:
- `loadArtikel()` memanggil `fetch()` (GET) lalu merender daftar artikel. Konten dibuat dengan `textContent` (bukan `innerHTML`) agar aman dari XSS.
- Form tambah artikel mengirim POST JSON beserta header `X-CSRF-Token`, menampilkan pesan hasil, lalu memuat ulang daftar **tanpa reload halaman**.
- Error jaringan/HTTP ditangkap dengan `try/catch` dan ditampilkan ke pengguna.

---

## 9. Skenario Pengujian

Isi kolom **Hasil** setelah pengujian dan lampirkan screenshot.

### Modul 10
| No | Skenario | Hasil yang diharapkan | Hasil |
|---|---|---|---|
| 1 | Buka `/artikel/index` | Daftar artikel tampil | ☐ |
| 2 | Tambah artikel valid | Data tersimpan, kembali ke daftar | ☐ |
| 3 | Tambah artikel dengan judul kosong | Pesan "Judul dan isi wajib diisi." | ☐ |
| 4 | Ubah artikel | Data berubah | ☐ |
| 5 | Hapus artikel | Data terhapus | ☐ |
| 6 | Buka `/foo/bar` | Halaman 404 | ☐ |
| 7 | Database belum diimpor | Pesan "Database belum siap..." | ☐ |

### Modul 11
| No | Skenario | Hasil yang diharapkan | Hasil |
|---|---|---|---|
| 8 | Registrasi dengan field kosong / email tidak valid | Ditolak dengan pesan | ☐ |
| 9 | Password < 8 karakter | "Password minimal 8 karakter." | ☐ |
| 10 | Email sudah terdaftar | "Email sudah terdaftar." | ☐ |
| 11 | Registrasi valid | Berhasil; password tersimpan sebagai hash | ☐ |
| 12 | Login benar | Masuk ke dashboard | ☐ |
| 13 | Login salah | Pesan error generik | ☐ |
| 14 | Akses dashboard tanpa login | Redirect ke login | ☐ |
| 15 | Logout | Session hilang, kembali ke login | ☐ |
| 16 | `/admin/kelola` sebagai user / admin | 403 / halaman admin | ☐ |

### Modul 12
| No | Skenario | Hasil yang diharapkan | Hasil |
|---|---|---|---|
| 17 | GET `/api/artikel.php` | JSON, status 200 | ☐ |
| 18 | GET saat tabel kosong | `"data":[]`, status 200 | ☐ |
| 19 | POST body kosong (sudah login) | 400 | ☐ |
| 20 | POST tanpa login | 401 | ☐ |
| 21 | POST tanpa/dengan CSRF salah | 403 | ☐ |
| 22 | POST valid | 201 | ☐ |
| 23 | PUT / PATCH / DELETE ID valid | 200 | ☐ |
| 24 | DELETE ID tidak ada | 404 | ☐ |
| 25 | Method tidak didukung (mis. OPTIONS) | 405 | ☐ |
| 26 | Database mati | 500 | ☐ |

---

## 10. Kendala dan Solusi

> Lengkapi dengan kendala yang Anda alami sendiri. Berikut hal-hal yang umum muncul pada proyek ini.

| Kendala | Penyebab | Solusi |
|---|---|---|
| Semua halaman 404 / `Not Found` | `mod_rewrite` belum aktif atau `AllowOverride` bukan `All` | Aktifkan `mod_rewrite` di `httpd.conf`, set `AllowOverride All`, restart Apache |
| CSS/JS tidak termuat, URL salah | Nama folder berbeda dari `BASE_URL` / `RewriteBase` | Samakan `BASE_URL` di `config.php` dan `RewriteBase` di `.htaccess` dengan nama folder |
| "Database belum siap" | `database.sql` belum diimpor atau kredensial salah | Impor `database.sql`, periksa `config.php` |
| Role admin tidak berubah setelah `UPDATE` | Role tersimpan di session saat login | Logout lalu login ulang |
| API mengembalikan 403 padahal sudah login | Header `X-CSRF-Token` tidak dikirim atau token kedaluwarsa | Ambil token dari halaman demo setelah login dan kirim lewat header |

**Catatan keterbatasan yang ditemukan saat meninjau kode:**
- Pada `Form::displayForm()`, field bertipe `select` belum memakai parameter `value` untuk menandai opsi terpilih. Akibatnya, pada halaman **Ubah Artikel** dropdown Status selalu menampilkan `Draft` (opsi pertama) meskipun artikel berstatus `Terbit`; pengguna harus memilih ulang agar status tidak tertimpa. Perbaikan: tambahkan atribut `selected` pada `<option>` yang nilainya sama dengan `$f['value']` dan kirim nilai status saat `addField()`.
- Tidak ada pembatasan percobaan login (*rate limiting*), sehingga rentan terhadap *brute force* bila dipublikasikan.
- Rute tulis pada API hanya dilindungi session + CSRF; belum ada pemisahan hak akses per role (semua user yang login dapat mengubah/menghapus artikel).

## 11. Kesimpulan

Melalui tiga modul ini, aplikasi berkembang dari CRUD sederhana menjadi aplikasi yang terstruktur: logika data dipisah dalam class OOP, akses dikendalikan oleh autentikasi dan role, dan data dapat dikonsumsi lewat REST API dengan Fetch. Praktik keamanan dasar yang diterapkan meliputi *prepared statement*, `htmlspecialchars`, `password_hash`/`password_verify`, regenerasi session, token CSRF, whitelist routing, serta penyembunyian detail error dari pengguna. Untuk penggunaan produksi masih diperlukan HTTPS, pembatasan percobaan login, pengaturan hak akses yang lebih rinci, dan pengelolaan log/konfigurasi rahasia di luar *webroot*.

---
