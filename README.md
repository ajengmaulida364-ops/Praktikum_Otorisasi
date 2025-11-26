# Praktikum: JWT Authentication & RBAC Authorization

1. Praktikum Autentikasi (Register & Login)
2. Praktikum Pembuatan Admin
3. Praktikum Implementasi RBAC (Role-Based Access Control)
4. Praktikum Proteksi Endpoint /directors


# Tahapan Implementasi RBAC

1. **Membuat dan Memodifikasi Database**
   - Membuat tabel users dengan kolom: id, username, password, role.
   - Menambahkan kolom role dengan default user.
   - Membuat tabel directors untuk data sutradara.
   - Menghapus database lama agar skema dapat dibuat ulang secara otomatis oleh script.

2. **Membuat Endpoint Registrasi**
   - Endpoint: /auth/register
   - User mendaftar dengan username dan password.
   - Password disimpan dalam bentuk hash.
   - Semua akun baru otomatis mendapatkan role **user**.

3. **Membuat Endpoint Registrasi Admin**
   - Endpoint: /auth/register-admin
   - Digunakan untuk membuat akun admin.
   - Password di-hash, role diset menjadi **admin**.
   - Hanya untuk keperluan pengujian modul.

4. **Membuat Endpoint Login**
   - Endpoint: /auth/login
   - Melakukan autentikasi username dan password.
   - Jika benar, server mengembalikan JWT.
   - Token berisi informasi:
     - id
     - username
     - role
   - JWT memiliki masa berlaku tertentu (misalnya 1 jam).

5. **Membuat Middleware Autentikasi & Autorisasi**
   - authenticateToken
     Memeriksa apakah JWT valid dan menempelkan payload ke req.user.
   - authorizeRole(role)  
     Memastikan hanya role tertentu (misalnya admin) yang dapat mengakses endpoint tertentu.

6. **Menggabungkan Middleware pada Endpoint**
   - **GET** /directors → publik (tidak perlu token).
   - **GET** /directors/:id → publik.
   - **POST** /directors → membutuhkan login (token wajib).
   - **PUT** /directors/:id → membutuhkan login **dan** role admin.
   - **DELETE** /directors/:id → membutuhkan login **dan** role admin.
   - Middleware dijalankan secara berurutan:
     1. Autentikasi (AuthN)
     2. Autorisasi (AuthZ)
     3. Handler (logika endpoint)


# Menjalankan dan Menguji Praktikum
1. Mengecek apakah server berjalan.
<img width="1366" height="768" alt="status" src="https://github.com/user-attachments/assets/6cd5539d-d182-4b85-953f-7b63015c4a69" />

2. Mengambil seluruh data directors.
<img width="1366" height="768" alt="alldirectors" src="https://github.com/user-attachments/assets/d9687291-c189-4916-804a-e2a9254d1045" />

3. Mengambil seluruh data directors setelah ada put yang dilakukan oleh admin.
<img width="1366" height="768" alt="final" src="https://github.com/user-attachments/assets/20197186-79ae-44e9-9fc5-eca465d493eb" />

4. Register user.
<img width="1366" height="768" alt="authregis" src="https://github.com/user-attachments/assets/4ab1eebe-6a48-4a23-b7d8-e2ad6aa84474" />

5. Register admin untuk testing.
<img width="1366" height="768" alt="authregisadmin" src="https://github.com/user-attachments/assets/6417ddc4-ef03-48de-b9de-8bef27874b1b" />

6. Login sebagai user untuk mendapatkan token.
<img width="1366" height="768" alt="authloginuser" src="https://github.com/user-attachments/assets/99c65a96-586c-4abf-a45c-e39188c61ff5" />

7. Login sebagai admin untuk mendapatkan token admin.
<img width="1366" height="768" alt="authloginadmin" src="https://github.com/user-attachments/assets/46ef61d4-7219-42bf-bf55-24da744ae2e0" />

8. Menambahkan directors.
<img width="1366" height="768" alt="adddirectors" src="https://github.com/user-attachments/assets/a7792736-3175-496f-a3e4-aab50a7a5e51" />

9. User mencoba melakukan penghapusan directors.
<img width="1366" height="768" alt="deleteuser" src="https://github.com/user-attachments/assets/574c2330-e06c-4d2a-a640-2bfa634f6f78" />

10. Admin mencoba melakukan penghapusan directors.
<img width="1366" height="768" alt="hapusadmin" src="https://github.com/user-attachments/assets/21cb0a3d-7f13-41fb-a04e-8655b52559b0" />

11. User mencoba mengedit data directors.
<img width="1366" height="768" alt="putuser" src="https://github.com/user-attachments/assets/cff069c1-1db1-408b-9d2c-f9aa919f307a" />

12. Admin mencoba mengedit data directors.

<img width="1366" height="768" alt="putadmin" src="https://github.com/user-attachments/assets/8c6668e9-3610-4eae-bb2d-ad3c10b8530e" />
