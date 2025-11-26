# Praktikum: JWT Authentication & RBAC Authorization

1. Praktikum Autentikasi (Register & Login)
2. Praktikum Pembuatan Admin
3. Praktikum Implementasi RBAC (Role-Based Access Control)
4. Praktikum Proteksi Endpoint `/directors`


# Tahapan Implementasi RBAC

1. **Membuat dan Memodifikasi Database**
   - Membuat tabel `users` dengan kolom: `id`, `username`, `password`, `role`.
   - Menambahkan kolom `role` dengan default `user`.
   - Membuat tabel `directors` untuk data sutradara.
   - Menghapus database lama agar skema dapat dibuat ulang secara otomatis oleh script.

2. **Membuat Endpoint Registrasi**
   - Endpoint: `/auth/register`
   - User mendaftar dengan `username` dan `password`.
   - Password disimpan dalam bentuk hash.
   - Semua akun baru otomatis mendapatkan role **user**.

3. **Membuat Endpoint Registrasi Admin**
   - Endpoint: `/auth/register-admin`
   - Digunakan untuk membuat akun admin.
   - Password di-hash, role diset menjadi **admin**.
   - Hanya untuk keperluan pengujian modul.

4. **Membuat Endpoint Login**
   - Endpoint: `/auth/login`
   - Melakukan autentikasi `username` dan `password`.
   - Jika benar, server mengembalikan JWT.
   - Token berisi informasi:
     - `id`
     - `username`
     - `role`
   - JWT memiliki masa berlaku tertentu (misalnya 1 jam).

5. **Membuat Middleware Autentikasi & Autorisasi**
   - `authenticateToken`  
     Memeriksa apakah JWT valid dan menempelkan payload ke `req.user`.
   - `authorizeRole(role)`  
     Memastikan hanya role tertentu (misalnya admin) yang dapat mengakses endpoint tertentu.

6. **Menggabungkan Middleware pada Endpoint**
   - **GET** `/directors` → publik (tidak perlu token).
   - **GET** `/directors/:id` → publik.
   - **POST** `/directors` → membutuhkan login (token wajib).
   - **PUT** `/directors/:id` → membutuhkan login **dan** role admin.
   - **DELETE** `/directors/:id` → membutuhkan login **dan** role admin.
   - Middleware dijalankan secara berurutan:
     1. Autentikasi (AuthN)
     2. Autorisasi (AuthZ)
     3. Handler (logika endpoint)


# Menjalankan dan Menguji Praktikum
1. Mengecek apakah server berjalan.

2. Mengambil seluruh data directors.

3. Mengambil seluruh data directors setelah ada put yang dilakukan oleh admin.

4. Register user.

5. Register admin untuk testing.

6. Login sebagai user untuk mendapatkan token.

7. Login sebagai admin untuk mendapatkan token admin.

8. Menambahkan directors.

9. User mencoba melakukan penghapusan directors.

10. Admin mencoba melakukan penghapusan directors.

11. User mencoba mengedit data directors.

12. Admin mencoba mengedit data directors.

