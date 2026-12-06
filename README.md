# Notification API & Web Admin (`notification_api`)

Backend REST API dan Web Admin berbasis **Python Flask**, **MySQL**, dan **Firebase Cloud Messaging (FCM HTTP v1)** untuk manajemen user, registrasi FCM token perangkat, serta pengiriman dan pelacakan riwayat push notification kampus.

Proyek ini dibuat untuk memenuhi tugas **Latihan Bab 7 — Dasar-Dasar API & Membangun REST API dengan Flask + MySQL** pada mata kuliah **Aplikasi Mobile (KB1185)**.

## Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Chaerul Azriel Ardiansyah |
| **NIM** | 1124160129 |
| **Kelas** | TI24PSE1 |
| **Program Studi** | Teknik Informatika — Institut Teknologi dan Bisnis Bina Sarana Global |
| **Mata Kuliah** | Aplikasi Mobile (KB1185) |
| **Dosen Pengampu** | I Ketut Gunawan, S.Kom., M.T.I. |

---

## Fitur Utama & Pengembangan Latihan Bab 7

Selain fitur dasar REST API dan Web Admin, proyek ini mencakup seluruh implementasi latihan Bab 7:

1. **(a) Filter Angkatan di Halaman Data User**
   - Menambahkan dropdown filter angkatan (`2022`, `2023`, `2024`) pada toolbar `templates/users.html`.
   - Mengirimkan query parameter `GET /api/users?angkatan=<tahun>` secara otomatis saat filter diubah.

2. **(b) Kirim Notifikasi per Prodi**
   - **Database:** Memperbarui tipe kolom `target_type` pada tabel `notifications` menjadi `ENUM('user', 'all', 'topic', 'prodi')`.
   - **Backend (`routes/admin_api.py`):** Menambahkan validasi field `prodi` (`422` jika kosong), menentukan daftar penerima aktif berdasarkan prodi (`WHERE prodi = %s AND is_active = 1`), dan mengirimkan push notification ke seluruh device milik penerima.
   - **Web Admin (`templates/send.html`):** Menambahkan opsi target **Per prodi** beserta dropdown prodi dinamis yang dimuat dari `GET /api/prodi`.
   - **Riwayat (`templates/history.html`):** Menampilkan label tujuan `🎓 prodi: <nama_prodi>` pada tabel riwayat notifikasi.

3. **(c) Endpoint Riwayat Notifikasi per User + Bonus UI**
   - **Backend (`routes/admin_api.py`):** Menambahkan endpoint `GET /api/users/<id>/notifications` dengan `JOIN` antara tabel `notification_recipients` dan `notifications`, mengembalikan status `404` jika user tidak ditemukan, serta memformat kolom `data` menggunakan `clean_notification()`.
   - **Bonus (`templates/users.html`):** Menampilkan daftar **Notifikasi Diterima** beserta waktu kirim dan badge status baca (`dibaca` / `belum dibaca`) langsung di dalam kartu **Ubah User**.

---

## Struktur Folder

```text
notification_api/
├── app.py                  # Entry point Flask, registrasi blueprint & error handler JSON
├── config.py               # Pembacaan konfigurasi dari file .env
├── db.py                   # Koneksi PyMySQL + helper query_all, query_one, execute
├── responses.py            # Format respons JSON seragam ok() dan error()
├── auth.py                 # Decorator @require_api_key & @require_firebase_user
├── fcm.py                  # Pengiriman push notification ke FCM HTTP v1
├── routes/
│   ├── admin_api.py        # Endpoint Web Admin (/api/...) dengan header X-API-Key
│   ├── mobile_api.py       # Endpoint Aplikasi Flutter (/api/me/...) dengan Bearer Token
│   ├── helpers.py          # Validasi profil & pembersihan payload respons
│   └── web.py              # Route halaman HTML Web Admin
├── screenshots/            # Bukti screenshot hasil pengujian Web Admin, Postman & HP
│   ├── datasemua.png
│   ├── notif_perprodi.png
│   ├── riwayat.png
│   ├── endpoint.png
│   ├── notifikasi_diterima.png
│   └── hp.jpeg
├── templates/              # base.html, send.html, users.html, devices.html, history.html
├── static/                 # api.js (fetch wrapper) & style.css
├── schema.sql              # Struktur tabel database kampus_notif
├── seed.sql                # Data contoh awal
├── requirements.txt        # Daftar dependensi Python
├── Dockerfile              # Konfigurasi image Docker
├── docker-compose.yml      # Konfigurasi alternatif menggunakan Docker
├── .env.example            # Template konfigurasi environment
├── .gitignore              # Mengabaikan .env, venv/, dan service-account.json
└── Notification API - Admin.postman_collection.json  # Koleksi endpoint Postman
```

---

## Cara Menjalankan Proyek

### Opsi 1: Laragon + Python Virtual Environment (Rekomendasi)

1. **Jalankan MySQL di Laragon**
   Buka Laragon, klik **Start All**, dan pastikan layanan **MySQL** berjalan pada port `3306`.

2. **Import Database**
   Import `schema.sql` dan `seed.sql` melalui HeidiSQL atau terminal MySQL:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```
   Pastikan kolom `target_type` sudah mendukung nilai `'prodi'`:
   ```sql
   USE kampus_notif;
   ALTER TABLE notifications
     MODIFY target_type ENUM('user', 'all', 'topic', 'prodi') NOT NULL;
   ```

3. **Siapkan Virtual Environment & Install Dependensi**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

4. **Konfigurasi File `.env` dan Service Account Firebase**
   Salin `.env.example` menjadi `.env`:
   ```bash
   copy .env.example .env
   ```
   Sesuaikan isi `.env`:
   ```env
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=kampus_notif

   ADMIN_API_KEY=isi-kunci-rahasia-admin-anda
   SERVICE_ACCOUNT_FILE=service-account.json

   HOST=0.0.0.0
   PORT=5000
   ```
   Letakkan file `service-account.json` dari Firebase Console di root folder `notification_api/`.

5. **Jalankan Server Flask**
   ```bash
   python app.py
   ```
   Akses Web Admin di browser melalui `http://localhost:5000`, lalu masukkan nilai `ADMIN_API_KEY` di pojok kanan atas dan klik **Simpan**.

### Opsi 2: Docker Compose

```bash
copy .env.example .env
# Isi ADMIN_API_KEY di .env dan sediakan service-account.json
docker compose up --build
```

---

## Daftar Endpoint Admin API

Semua endpoint di bawah prefix `/api` (kecuali `/api/health`) wajib menyertakan header:
```http
X-API-Key: <ADMIN_API_KEY>
```

Koleksi seluruh endpoint di bawah juga tersedia pada file `Notification API - Admin.postman_collection.json` untuk langsung di-import ke Postman.

| Method | Endpoint | Fungsi |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Mengecek status server (tanpa API key) |
| `GET` | `/api/stats` | Ringkasan jumlah user, device, notifikasi, dan belum dibaca |
| `GET` | `/api/users` | Daftar user (mendukung filter `?search=&prodi=&angkatan=&role=`) |
| `GET` | `/api/users/<id>` | Detail user beserta daftar device dan statistik notifikasi |
| `PUT` | `/api/users/<id>` | Mengubah data user (termasuk `role` dan `is_active`) |
| `DELETE` | `/api/users/<id>` | Menghapus user beserta device & kotak masuknya |
| `GET` | `/api/users/<id>/notifications` | Daftar notifikasi yang diterima user beserta status bacanya |
| `GET` | `/api/prodi` | Daftar prodi beserta jumlah user untuk dropdown |
| `GET` | `/api/devices` | Daftar seluruh device / FCM token dan pemiliknya |
| `DELETE` | `/api/devices/<id>` | Menghapus device |
| `GET` | `/api/notifications` | Riwayat seluruh notifikasi terkirim |
| `GET` | `/api/notifications/<id>` | Detail notifikasi beserta penerima & respons FCM |
| `POST` | `/api/notifications` | Mengirim notifikasi FCM (`user`, `all`, `topic`, atau `prodi`) & simpan ke DB |

### Contoh Payload `POST /api/notifications` (Per Prodi)

```json
{
  "target_type": "prodi",
  "prodi": "Sistem Informasi",
  "title": "Jadwal UTS Sistem Informasi",
  "body": "UTS dimulai hari Senin pukul 08.00 WIB.",
  "image": null,
  "data": {
    "kategori": "pengumuman"
  }
}
```

---

## Screenshot Hasil Pengujian

### 1. Filter Angkatan pada Halaman Data User — Latihan (a)
![Filter Angkatan](screenshots/datasemua.png)

### 2. Form Kirim Notifikasi Target Per Prodi — Latihan (b)
![Kirim Notifikasi Per Prodi](screenshots/notif_perprodi.png)

### 3. Label Tujuan Prodi pada Halaman Riwayat — Latihan (b)
![Riwayat Notifikasi Prodi](screenshots/riwayat.png)

### 4. Uji Endpoint `GET /api/users/<id>/notifications` di Postman — Latihan (c)
![Postman User Notifications](screenshots/endpoint.png)

### 5. Daftar Notifikasi Diterima di Form Ubah User — Bonus Latihan (c)
![Notifikasi Diterima User](screenshots/notifikasi_diterima.png)

### 6. Notifikasi Berhasil Masuk ke HP
Notifikasi yang dikirim dari Web Admin berhasil diterima secara *real-time* pada panel notifikasi HP.

<p align="center">
  <img src="screenshots/hp.jpeg" alt="Notifikasi Berhasil Masuk ke HP" width="320" />
</p>

---

## Catatan Keamanan

- File `.env`, `service-account.json`, dan folder `venv/` **tidak di-commit** ke repository karena sudah didaftarkan di `.gitignore`.
- Seluruh query database menggunakan parameterized query (`%s`) untuk mencegah SQL Injection.