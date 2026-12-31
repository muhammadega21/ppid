# e-news

> Portal berita berbasis web untuk membaca, mencari, mengelola, menyukai, dan menyimpan artikel.

[![Laravel](https://img.shields.io/badge/Laravel-10-red)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-blue)](https://www.php.net/)
[![License](https://img.shields.io/badge/License-MIT-green)](https://opensource.org/licenses/MIT)

## Overview

**e-news** adalah aplikasi portal berita yang dibangun menggunakan Laravel 10. Aplikasi ini menyediakan halaman publik untuk menjelajahi artikel berdasarkan kategori, tag, pengguna, atau pencarian, serta halaman dashboard untuk mengelola konten.

Pengguna dapat membuat akun, masuk, mengelola profil, menyukai atau menyimpan artikel, dan mengikuti berita pilihan. Penulis dapat membuat, mengubah, dan menghapus artikel beserta gambar serta kategori melalui dashboard.

## Preview

Belum ada tangkapan layar aplikasi yang disertakan di repository. Anda dapat menambahkan gambar preview ke direktori `docs/images/` dan memperbarui bagian ini.

## Features

- Registrasi, login, logout, dan autentikasi pengguna
- Daftar berita dengan paginasi
- Pencarian berita berdasarkan judul dan tag
- Filter berita berdasarkan kategori, tag, dan penulis
- Tampilan detail artikel dengan slug
- Berita pilihan dan rekomendasi acak
- Like, dislike, dan bookmark artikel
- Halaman artikel yang disukai dan disimpan
- Dashboard untuk membuat, mengedit, dan menghapus artikel
- Pengelolaan kategori
- Pengelolaan profil pengguna
- Manajemen pengguna untuk akun yang berwenang
- Upload dan penyimpanan gambar artikel

## Tech Stack

**Frontend:**

- Blade Template
- CSS
- JavaScript
- Vite

**Backend:**

- PHP 8.1+
- Laravel 10
- Eloquent ORM
- Laravel Sanctum
- Carbon
- Eloquent Sluggable

**Database:**

- MySQL

**Tools:**

- Composer
- npm
- PHPUnit
- Laravel Pint
- Clockwork

## Getting Started

### Prerequisites

- PHP 8.1 atau lebih baru
- Composer
- Node.js dan npm
- MySQL
- Ekstensi PHP yang diperlukan oleh Laravel

### Installation

1. Clone repository.

    ```bash
    git clone https://github.com/username/e-news.git
    cd e-news
    ```

2. Install dependency PHP.

    ```bash
    composer install
    ```

3. Install dependency frontend.

    ```bash
    npm install
    ```

4. Buat berkas environment.

    ```bash
    cp .env.example .env
    ```

    Pada Windows Command Prompt, gunakan:

    ```cmd
    copy .env.example .env
    ```

5. Generate application key.

    ```bash
    php artisan key:generate
    ```

6. Buat database MySQL, kemudian sesuaikan konfigurasi pada `.env`.

    ```env
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=e_news
    DB_USERNAME=root
    DB_PASSWORD=
    ```

7. Jalankan migration dan seeder.

    ```bash
    php artisan migrate --seed
    ```

8. Buat symbolic link untuk penyimpanan publik.

    ```bash
    php artisan storage:link
    ```

9. Jalankan frontend dan backend secara terpisah.

    ```bash
    npm run dev
    ```

    ```bash
    php artisan serve
    ```

10. Buka aplikasi melalui URL yang ditampilkan oleh `php artisan serve`, biasanya `http://127.0.0.1:8000`.

## Environment Variables

Konfigurasi utama yang perlu diperiksa pada berkas `.env`:

| Variable | Description | Required |
| --- | --- | --- |
| `APP_NAME` | Nama aplikasi | Yes |
| `APP_ENV` | Environment aplikasi | Yes |
| `APP_KEY` | Application key Laravel | Yes |
| `APP_URL` | URL aplikasi | Yes |
| `DB_CONNECTION` | Driver database | Yes |
| `DB_HOST` | Host database | Yes |
| `DB_PORT` | Port database | Yes |
| `DB_DATABASE` | Nama database | Yes |
| `DB_USERNAME` | Username database | Yes |
| `DB_PASSWORD` | Password database | No |
| `FILESYSTEM_DISK` | Disk penyimpanan file | Yes |

## Project Structure

```text
e-news/
├── app/
│   ├── Http/Controllers/   # Logika request dan dashboard
│   └── Models/             # Model Post, Category, User, dan Action
├── database/
│   ├── migrations/         # Struktur tabel database
│   └── seeders/            # Data awal aplikasi
├── public/                 # Aset publik dan file upload
├── resources/
│   ├── css/                # Sumber stylesheet
│   ├── js/                 # Sumber JavaScript
│   └── views/              # Template Blade
├── routes/
│   └── web.php             # Rute halaman web
├── tests/                  # Automated tests
├── .env.example
├── composer.json
├── package.json
└── README.md
```

## API Documentation

Proyek ini saat ini berfokus pada rute web. Rute API bawaan tersedia di `routes/api.php`, tetapi dokumentasi endpoint API khusus belum disediakan.

## Database

Database menggunakan MySQL dan dikelola melalui Laravel Migration. Model utama aplikasi adalah:

- `users` — data akun pengguna
- `categories` — kategori berita
- `posts` — artikel berita
- `actions` — like, dislike, dan bookmark pengguna

Untuk menerapkan perubahan schema:

```bash
php artisan migrate
```

Untuk menghapus seluruh tabel dan menjalankan migration ulang:

```bash
php artisan migrate:fresh --seed
```

> Perintah `migrate:fresh` akan menghapus seluruh data database. Gunakan hanya pada environment development.

## Testing

Jalankan test PHPUnit:

```bash
php artisan test
```

Atau:

```bash
vendor/bin/phpunit
```

## Future Improvements

- Menambahkan screenshot dan live demo
- Menyediakan dokumentasi API
- Menambahkan fitur komentar
- Menambahkan editor rich text untuk konten artikel
- Menambahkan notifikasi dan sistem role yang lebih terperinci
- Menambahkan test coverage yang lebih lengkap
- Menambahkan dukungan deployment dan containerization

## License

Repository mengikuti lisensi MIT seperti yang tercantum pada metadata Composer. Pastikan berkas `LICENSE` ditambahkan sebelum mendistribusikan proyek secara resmi.

## Author

**Muhammad Ega Dermawan**

- Portfolio: [mhdegadermawan.vercel.app](https://mhdegadermawan.vercel.app/)
