# Bus Fleet & Service Planner

![Bus Fleet & Service Planner Banner](./banner.jpeg)

# Bus Fleet & Service Planner

Sistem pemantauan aset armada bus dan penjadwalan perawatan berkala (*preventive* & *corrective maintenance*) untuk kebutuhan operasional divisi **Service Planner**.

Aplikasi ini memisahkan antarmuka dan pemrosesan data secara tegas: seluruh aturan bisnis, kalkulasi jatuh tempo kilometer/tanggal servis, pengecekan hak akses (*RBAC*), serta pencatatan riwayat perubahan dijalankan di sisi server (**PHP + PostgreSQL**), sedangkan **Vue 3** hanya bertugas menampilkan data dan mengirim input pengguna.

## Stack Teknologi

- **Backend:** PHP 8.3+ (REST API, PDO)
- **Database:** PostgreSQL 15+
- **Frontend:** Vue 3, TypeScript, Vite, Pinia, Vue Router, Axios

## Struktur Direktori

```text
bus-fleet-planner/
├── backend/
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/V1/
│   │   │   ├── Middleware/
│   │   │   └── Requests/
│   │   ├── Models/
│   │   ├── Repositories/
│   │   └── Services/
│   ├── config/
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── public/
│   ├── routes/
│   └── tests/
└── frontend/
    └── src/
        ├── api/
        ├── components/
        ├── composables/
        ├── layouts/
        ├── router/
        ├── stores/
        ├── types/
        └── views/
```

## Prasyarat

- PHP >= 8.3 dengan ekstensi `pdo_pgsql`, `mbstring`, `openssl`, dan `json`
- Composer
- PostgreSQL >= 15
- Node.js >= 20 & npm

## Instalasi & Menjalankan Secara Lokal

### 1. Database PostgreSQL

Buat database baru dengan nama `bus_fleet_planner`, lalu jalankan file migrasi secara berurutan:

```bash
psql -U postgres -d bus_fleet_planner -f backend/database/migrations/001_create_users_table.sql
psql -U postgres -d bus_fleet_planner -f backend/database/migrations/002_create_buses_table.sql
psql -U postgres -d bus_fleet_planner -f backend/database/migrations/003_create_service_schedules_table.sql
psql -U postgres -d bus_fleet_planner -f backend/database/migrations/004_create_maintenance_logs_table.sql
psql -U postgres -d bus_fleet_planner -f backend/database/migrations/005_create_audit_logs_table.sql
```

Buat hash password Argon2id melalui CLI PHP sebelum memasukkan data user awal:

```bash
php -r "echo password_hash('PasswordBaru123!', PASSWORD_ARGON2ID) . PHP_EOL;"
```

Salin hash tersebut ke `backend/database/seeders/seed_initial_data.sql`, lalu jalankan seeder:

```bash
psql -U postgres -d bus_fleet_planner -f backend/database/seeders/seed_initial_data.sql
```

### 2. Backend (PHP API)

```bash
cd backend
cp .env.example .env
composer install
```

Sesuaikan konfigurasi database dan origin frontend pada `backend/.env`, lalu jalankan server pengembangan dengan mengarahkan *document root* ke folder `public/`:

```bash
php -S 127.0.0.1:8000 -t public
```

### 3. Frontend (Vue 3)

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Aplikasi dapat diakses di `http://localhost:5173`.

## Hak Akses Pengguna (RBAC)

| Role | Hak Akses |
| :--- | :--- |
| `admin` | Akses penuh ke monitoring armada, penjadwalan servis, dan pembaruan odometer |
| `service_planner` | Monitoring armada, membuat & menyelesaikan jadwal servis, serta memperbarui odometer |
| `viewer` | Melihat ringkasan dashboard, daftar armada, dan jadwal servis (*read-only*) |

## Catatan Keamanan

- Jangan pernah melakukan commit file `.env` ke repositori.
- Pada lingkungan *production*, arahkan `DocumentRoot` web server (Nginx/Apache) hanya ke `backend/public/` dan pastikan `APP_DEBUG=false` serta HTTPS aktif.
- Setiap perubahan odometer, pembuatan jadwal, dan penyelesaian servis otomatis tercatat pada tabel `audit_logs`.

---

## Kontribusi & Pemeliharaan

Sistem ini dikembangkan secara modular untuk mendukung kelancaran operasional divisi **Service Planner** dalam memastikan kesiapan armada bus, meminimalkan *down-time*, serta menjaga transparansi dan akuntabilitas data melalui pencatatan audit yang ketat di sisi server.

Bagi pengembang yang ingin melakukan penyesuaian fitur, silakan buat *branch* baru dengan penamaan yang sesuai (`feature/`, `bugfix/`) dan pastikan seluruh pengujian lokal serta validasi keamanan lolos sebelum mengajukan *Pull Request*.

Untuk pertanyaan teknis, kendala, atau diskusi pengembangan lebih lanjut, silakan hubungi tim tim teknis melalui **GitHub Issues** atau kontak internal divisi IT armada.

