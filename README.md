<div align="center">

# KampusKu (CampusHub)

**Portal Event & Registrasi Kampus Berbasis Web & REST API**

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Sanctum](https://img.shields.io/badge/Laravel_Sanctum-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

</div>

---

## Ringkasan Proyek

**KampusKu (CampusHub)** adalah aplikasi web dan REST API untuk manajemen acara kampus (*campus events*), pendaftaran peserta, ulasan/komentar acara, serta statistik admin. Proyek utama berada di direktori [`CampusHub/`](./CampusHub) yang dibangun dengan **Laravel 12**, **Laravel Sanctum**, **Vue 3**, **Tailwind CSS 4**, dan **Vite 7**, disertai koleksi pengujian **Postman** dan **PHPUnit Feature Tests**.

### Highlight Teknis
- **Autentikasi Token API (`Laravel Sanctum`):** Login/logout dengan bearer token untuk proteksi endpoint pengguna dan admin.
- **Role-Based Access Control:** Pembatasan akses statistik admin (`/api/admin/stats` mengembalikan `403` untuk non-admin dan `401` tanpa token).
- **Validasi & Integritas Data:** Pencegahan pendaftaran ganda (`409 Conflict`), validasi rating komentar (`1–5`), dan sanitasi tag HTML sebelum komentar disimpan.
- **Automated API Testing & Postman Collection:** Pengujian otomatis via `PHPUnit` (`tests/Feature/ApiTest.php`) serta skenario uji terstruktur di `postman/CampusHub.postman_collection.json`.

---

## Fitur Utama

- **Eksplorasi & Pencarian Acara:** Daftar acara kampus publik dengan fitur pencarian (`GET /api/events?search=...`).
- **Pendaftaran Acara:** Mahasiswa dapat melihat daftar pendaftaran, mendaftar acara dengan jumlah tiket, dan membatalkan pendaftaran miliknya sendiri.
- **Komentar & Rating Acara:** Pengguna terautentikasi dapat memberikan ulasan dan rating `1–5` pada acara.
- **Dashboard Statistik Admin:** Ringkasan metrik acara dan registrasi khusus peran `Admin`.

---

## Tech Stack

| Kategori | Teknologi |
| --- | --- |
| **Backend & Auth** | PHP 8.2+, Laravel 12, Laravel Sanctum 4 |
| **Frontend** | Vue 3, Vite 7, Tailwind CSS 4, Axios |
| **Testing & API Docs** | PHPUnit 11, Postman Collection |

---

## Struktur Direktori

```text
.
├── CampusHub/                           # Aplikasi utama Laravel 12 + Vue 3 + Sanctum API
│   ├── app/Http/Controllers/Api/        # Auth, Event, Registration, EventComment, AdminStats
│   ├── app/Models/                      # User, Event, Registration, EventComment
│   ├── routes/api.php                   # Definisi endpoint REST API
│   ├── postman/                         # Koleksi Postman siap uji
│   └── tests/Feature/ApiTest.php        # Feature tests untuk alur API & error codes
├── taskflow-ch1/                        # Modul awal PHP + CSS
└── taskflow-ch2/                        # Modul awal HTML + PHP
```

---

## Dokumentasi API & Setup

<details>
<summary><b>1. Daftar Endpoint REST API (CampusHub)</b></summary>

| Metode | Endpoint | Akses | Keterangan |
| --- | --- | --- | --- |
| `POST` | `/api/login` | Publik | Login dan menghasilkan Sanctum bearer token |
| `GET` | `/api/events?search=AI` | Publik | Daftar & pencarian acara kampus |
| `GET` | `/api/registrations` | Bearer Token | Daftar registrasi milik pengguna |
| `POST` | `/api/registrations` | Bearer Token | Daftar acara (`event_id`, `quantity`) |
| `DELETE` | `/api/registrations/{id}` | Bearer Token | Batalkan registrasi milik sendiri |
| `POST` | `/api/events/{id}/comments` | Bearer Token | Tambah komentar & rating (`1–5`) |
| `GET` | `/api/admin/stats` | Admin Token | Statistik ringkasan untuk admin |
| `POST` | `/api/logout` | Bearer Token | Revoke token aktif |

</details>

<details>
<summary><b>2. Panduan Setup Lokal & Pengujian</b></summary>

```powershell
cd CampusHub

# Install dependensi PHP & frontend
composer install
npm install

# Salin env & generate app key
Copy-Item .env.example .env
php artisan key:generate

# Migrasi database & seed akun demo
php artisan migrate --seed

# Jalankan API server (port 8001) & Vite
php artisan serve --host 127.0.0.1 --port 8001
npm run dev
```

### Akun Demo (Seed)
| Peran | Email | Password |
| --- | --- | --- |
| Student | `student@campushub.com` | `student123` |
| Admin | `admin@campushub.com` | `admin123` |

### Menjalankan Pengujian
```powershell
php artisan test tests/Feature/ApiTest.php
```
Atau impor `CampusHub/postman/CampusHub.postman_collection.json` ke Postman (`baseUrl`: `http://127.0.0.1:8001`).

</details>
