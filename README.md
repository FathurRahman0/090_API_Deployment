# 📚 API Manajemen Komik

REST API sederhana untuk mengelola data komik menggunakan **Node.js, Express.js, Sequelize, dan PostgreSQL (Supabase)**. API ini menyediakan fitur autentikasi pengguna serta operasi CRUD (Create, Read, Update, Delete) untuk data komik.

Project ini dideploy menggunakan **Vercel**.

## 🚀 Fitur

- **Register:** Mendaftarkan akun pengguna baru.
- **Login:** Autentikasi pengguna menggunakan email dan password.
- **JWT Authentication:** Melindungi endpoint tertentu menggunakan JSON Web Token.
- **Create Komik:** Menambahkan data komik.
- **Read Komik:** Menampilkan seluruh data dan detail komik.
- **Update Komik:** Mengubah data komik.
- **Delete Komik:** Menghapus data komik.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Node.js | Runtime JavaScript |
| Express.js | Framework REST API |
| Sequelize | ORM untuk database |
| PostgreSQL | Database |
| Supabase | Database hosting |
| JWT | Autentikasi pengguna |
| Bcrypt | Hashing password |
| Vercel | Deployment API |
| Postman | Pengujian endpoint |

## 🌐 Deployment

**Base URL:**

```text
https://090-api-deployment-cyue.vercel.app
```

## 📌 API Endpoints

### 1. Authentication

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/api/register` | Registrasi pengguna |
| POST | `/api/login` | Login pengguna |

### 2. Komik

| Method | Endpoint | Authentication | Keterangan |
|---|---|---|---|
| GET | `/api/komik` | Public | Melihat semua komik |
| GET | `/api/komik/:id` | Public | Melihat detail komik |
| POST | `/api/komik` | Required | Menambahkan komik |
| PUT | `/api/komik/:id` | Required | Mengubah komik |
| DELETE | `/api/komik/:id` | Required | Menghapus komik |

**Format data komik:**

```json
{
  "title": "Judul Komik",
  "description": "Deskripsi komik",
  "author": "Nama Penulis"
}
```

Untuk endpoint yang membutuhkan autentikasi, gunakan header:

```text
Authorization: Bearer <token>
```

Token diperoleh setelah pengguna berhasil login.

## 🖼️ Dokumentasi Pengujian API

Seluruh endpoint diuji menggunakan Postman.

### 1. Register

Proses pendaftaran akun pengguna menggunakan email dan password.

<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/23f2252f-638f-462b-a042-3bb2c7a2fb93" />

### 2. Login

Proses autentikasi pengguna. Jika berhasil, API akan memberikan JWT token untuk mengakses endpoint yang dilindungi.

<img width="1534" height="863" alt="image" src="https://github.com/user-attachments/assets/10b579f1-348f-47fd-8bfc-b56d6c5154f7" />

### 3. Menambahkan Data Komik

Menambahkan data komik baru dengan mengirimkan title, description, dan author. Endpoint ini membutuhkan JWT token.

<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/941c05d7-5d8d-4384-b3e6-0adb729c12de" />

### 4. Melihat Data Komik

Menampilkan data komik yang tersimpan di database melalui endpoint GET.

<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/c59e2b10-94dd-4d48-b7c1-1724291012fc" />

### 5. Mengedit Data Komik

Memperbarui informasi komik berdasarkan ID menggunakan method PUT. Endpoint ini membutuhkan JWT token.

<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/66ec9adf-fe64-4735-b2d1-4da6d33a141e" />

### 6. Menghapus Data Komik

Menghapus data komik berdasarkan ID menggunakan method DELETE. Endpoint ini membutuhkan JWT token.

<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/95a25edc-05f2-4770-b6b8-75222457ac1d" />

## ⚙️ Menjalankan Project Secara Lokal

1. Clone repository:

```bash
git clone <URL_REPOSITORY>
```

2. Masuk ke direktori project:

```bash
cd <NAMA_FOLDER>
```

3. Install dependencies:

```bash
npm install
```

4. Buat file `.env` dan sesuaikan konfigurasi database serta autentikasi.

Contoh variabel lingkungan:

```env
NODE_ENV=development

DB_USER=
DB_PASS=
DB_DATABASE=
DB_HOST=
DB_PORT=
DB_DIALECT=postgres

JWT_SECRET=
JWT_EXPIRES=
```

Untuk deployment production, konfigurasi koneksi database menggunakan `POSTGRES_URL` sesuai konfigurasi Vercel.

5. Jalankan aplikasi menggunakan script yang tersedia di `package.json`.

## ✅ Pengujian

Pengujian API dilakukan menggunakan Postman dengan mencakup:

- Registrasi dan login pengguna.
- Pengambilan JWT token.
- Penambahan data komik.
- Pengambilan seluruh data komik.
- Pengubahan data komik.
- Penghapusan data komik.
- Pengujian autentikasi pada endpoint protected.

---

**Project:** API Manajemen Komik  
**Deployment:** Vercel  
**Database:** Supabase PostgreSQL  
**API Testing:** Postman
#bagian Register
<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/23f2252f-638f-462b-a042-3bb2c7a2fb93" />
#Bagian Login
<img width="1534" height="863" alt="image" src="https://github.com/user-attachments/assets/10b579f1-348f-47fd-8bfc-b56d6c5154f7" />
Bagian Masukin buku
<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/941c05d7-5d8d-4384-b3e6-0adb729c12de" />
bagian melihat data
<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/c59e2b10-94dd-4d48-b7c1-1724291012fc" />
bagian edit data
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/66ec9adf-fe64-4735-b2d1-4da6d33a141e" />
bagian hapus data
<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/95a25edc-05f2-4770-b6b8-75222457ac1d" />
