# Praktikum 12 – Integrasi API dan Web Dinamis

## Deskripsi
Project ini merupakan implementasi REST API untuk mengelola data artikel menggunakan PHP, MySQL, dan JavaScript Fetch API.

API digunakan untuk mengambil, menambahkan, mengubah, dan menghapus data artikel secara dinamis.

## Teknologi
- PHP
- MySQL
- JavaScript Fetch API
- HTML dan CSS
- XAMPP
- Visual Studio Code

## Struktur Project
```text
intergrasi_oop/
├── api/
│   └── artikel.php
├── assets/
│   └── js/
│       └── artikel-api.js
├── class/
│   ├── Database.php
│   ├── Form.php
│   └── Auth.php
├── module/
│   └── artikel/
│       └── api-demo.php
├── config.php
├── index.php
└── README.md
```

## Alamat API

Endpoint API artikel:

```text
http://localhost/Lab10web_00P/intergrasi_oop/api/artikel.php
```

Halaman untuk menggunakan API:

```text
http://localhost/Lab10web_00P/intergrasi_oop/index.php/artikel/api-demo
```

## Metode HTTP

| Metode | Fungsi |
|---|---|
| GET | Mengambil seluruh data artikel atau berdasarkan ID |
| POST | Menambahkan artikel baru |
| PUT | Mengubah data artikel |
| PATCH | Mengubah sebagian data artikel |
| DELETE | Menghapus artikel |

Untuk mengambil artikel berdasarkan ID, gunakan parameter:

```text
api/artikel.php?id=1
```

## Format Data Request

Data artikel dikirim menggunakan format JSON dengan field:

<img width="359" height="232" alt="Screenshot 2026-12-14 153525" src="https://github.com/user-attachments/assets/30d3641e-4943-4ce5-a56e-555b31e78e21" />


## Format Response

Contoh response ketika data berhasil diambil:

<img width="329" height="176" alt="Screenshot 2026-12-14 155927" src="https://github.com/user-attachments/assets/a058f4a5-b474-4424-b97e-9cca9daf9fbc" />

Response berisi status keberhasilan, pesan, dan data artikel.

## Autentikasi

Pengguna harus login terlebih dahulu untuk melakukan operasi yang mengubah data, yaitu POST, PUT, PATCH, dan DELETE.

Jika belum login, API akan memberikan response JSON yang meminta pengguna untuk login terlebih dahulu.

## Cara Menjalankan Project

1. Jalankan Apache dan MySQL melalui XAMPP.
2. Pastikan database project sudah dibuat dan dikonfigurasi.
3. Letakkan folder project di dalam `htdocs`.
4. Buka browser.
5. Akses alamat API untuk melihat data artikel.
6. Buka halaman API Demo untuk mencoba fitur pengelolaan artikel.

## Pengujian API

Pengujian dilakukan menggunakan browser dan JavaScript Fetch API.

Pengujian meliputi:
- GET untuk mengambil data artikel.
- POST untuk menambahkan artikel.
- PUT/PATCH untuk mengubah data artikel.
- DELETE untuk menghapus artikel.
- Pengujian autentikasi sebelum melakukan perubahan data.

## Kesimpulan

Melalui praktikum ini, REST API dapat digunakan untuk mengelola data artikel menggunakan metode HTTP. JavaScript Fetch API membantu menghubungkan halaman web dengan API sehingga data dapat ditampilkan dan dikelola secara dinamis.
