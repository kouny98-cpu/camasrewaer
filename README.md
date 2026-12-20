
# CAMASREWAER

Platform tools modern dengan desain Blue + Black.

## Teknologi
- Node.js
- Express.js
- PostgreSQL
- bcryptjs
- Express Session
- HTML, CSS, JavaScript

## Fitur
- Register akun
- Login akun
- Password terenkripsi
- Dashboard pengguna
- Logout
- Animasi modern
- Responsive untuk HP dan komputer
- Session login
- Database PostgreSQL

## Instalasi Lokal

Pastikan Node.js sudah terpasang.

Jalankan:

```bash
npm install
```

Buat file `.env` dan isi:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/camasrewaer
SESSION_SECRET=ganti_dengan_secret_acak_yang_panjang
NODE_ENV=development
PORT=3000
```

Jalankan aplikasi:

```bash
npm start
```

Buka browser:

```text
http://localhost:3000
```

## Deploy ke Railway

1. Upload semua kode proyek ke GitHub.
2. Buka Railway.
3. Buat project baru.
4. Hubungkan repository GitHub.
5. Tambahkan PostgreSQL.
6. Tambahkan environment variables.

```env
DATABASE_URL=${{Postgres.DATABASE_URL}}
SESSION_SECRET=isi_secret_acak_yang_aman
NODE_ENV=production
```

7. Deploy proyek.
8. Buka domain Railway.

## Struktur Folder

```text
camasrewaer/
├── public/
│   ├── index.html
│   ├── register.html
│   ├── dashboard.html
│   ├── app.js
│   └── style.css
├── server.js
├── package.json
├── .env.example
├── .gitignore
└── README.md
```

## Keamanan
- Password disimpan dalam bentuk hash.
- Session digunakan untuk autentikasi.
- Database PostgreSQL.
- Jangan membagikan SESSION_SECRET.
- Jangan mengunggah file `.env` ke GitHub.

## Nama Proyek

CAMASREWAER

Theme: Blue + Black

Platform: Railway

Backend: Node.js
