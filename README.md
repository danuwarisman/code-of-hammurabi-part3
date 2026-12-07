# The Code of Hammurabi — NestJS + PostgreSQL + Prisma

> Tugas Perkuliahan Bab 10: Implementasi REST API + PostgreSQL + ORM (Prisma)  
> Lanjutan proyek Bab 9 (NestJS REST API in-memory) — kini data tersimpan permanen di PostgreSQL.  
> Tema: The Code of Hammurabi (Prasasti Monolit Hukum Babilonia)

## Deskripsi Proyek
Backend NestJS (`/backend`) mengelola entitas **Law** (titah hukum Hammurabi) dengan CRUD REST API. Pada Bab 10, penyimpanan in-memory diganti dengan **PostgreSQL** melalui **Prisma ORM**. Controller tetap sama; logika akses data dipindah ke Prisma (`PrismaService`).

Frontend React + Vite (`/frontend`) tetap memakai Bootstrap dan terhubung ke endpoint `/laws` yang sama.

## Tech Stack
- Backend: NestJS, TypeScript, class-validator, Prisma ORM
- Database: PostgreSQL
- Frontend: React + Vite + Bootstrap (lanjutan project sebelumnya)

## Struktur Penting
```text
code-of-hammurabi-nest/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma                  # Model Prisma (Law)
│   │   └── migrations/                    # Hasil migrasi
│   ├── src/
│   │   ├── prisma/
│   │   │   ├── prisma.module.ts           # PrismaModule (Global)
│   │   │   └── prisma.service.ts          # PrismaService (provider)
│   │   ├── laws/
│   │   │   ├── dto/                       # DTO + validasi
│   │   │   ├── entities/law.entity.ts     # Tipe entity
│   │   │   ├── laws.controller.ts         # Controller (tidak diubah strukturnya)
│   │   │   ├── laws.service.ts            # Service pakai Prisma Client
│   │   │   └── laws.module.ts
│   │   ├── app.module.ts                  # Import PrismaModule + LawsModule
│   │   └── main.ts                        # ValidationPipe + CORS
│   ├── .env.example
│   └── package.json
├── frontend/                              # React + Bootstrap (client)
├── docs/screenshots/                      # Screenshot bukti pengujian
└── README.md
```

## Model Prisma (`schema.prisma`)
Model utama `Law` (minimal 1 model, sesuai tema):
- `id` Int @id @default(autoincrement())
- `pasalNum` Int @unique (nomor pasal unik)
- `title` String
- `caste` String (Awilum / Mushkenum / Wardum)
- `text` String
- `logic` String? (opsional)
- `isActive` Boolean @default(true)
- `createdAt` DateTime @default(now())

## Endpoint API
| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/laws` | Ambil semua titah (opsional filter `?caste=Awilum`) |
| GET | `/laws/stats` | Statistik jumlah titah per kasta (nilai tambah) |
| GET | `/laws/:id` | Ambil titah by ID |
| POST | `/laws` | Tambah titah baru |
| PATCH | `/laws/:id` | Update titah |
| DELETE | `/laws/:id` | Hapus titah |

## Cara Menjalankan (Lokal)

### 1. Siapkan PostgreSQL
Pastikan PostgreSQL berjalan, lalu buat database:

```sql
CREATE DATABASE hammurabi_db;
```

### 2. Backend
```bash
cd backend
npm install
```

Buat file `.env` dari contoh:
```bash
copy .env.example .env
```
Isi `DATABASE_URL` sesuai kredensial PostgreSQL lokal Anda:
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/hammurabi_db?schema=public"
PORT=3000
```

Jalankan migrasi Prisma:
```bash
npx prisma migrate dev --name init
npx prisma generate
```

Jalankan server:
```bash
npm run start:dev
```
Backend: `http://localhost:3000` (endpoint: `/laws`)

### 3. Frontend (opsional, untuk demo integrasi)
```bash
cd frontend
npm install
npm run dev
```
Frontend: `http://localhost:5173`

## Bukti Pemenuhan Bab 10
- [x] PostgreSQL lokal + database aplikasi (`hammurabi_db`).
- [x] `schema.prisma` berisi model `Law` sesuai entitas aplikasi.
- [x] Migrasi Prisma dijalankan (`prisma migrate dev`) dan tabel terbentuk.
- [x] `PrismaService` dibuat sebagai provider, dipakai oleh `LawsService` (menggantikan array in-memory) tanpa mengubah controller.
- [x] CRUD (create/read/update/delete) berjalan via Prisma Client dan data permanen (tetap ada setelah server restart).
- [x] Nilai tambah: endpoint query lanjutan `GET /laws/stats` (count/group by caste) dan filter `GET /laws?caste=...`.
- [x] Screenshot tahapan & tampilan desktop/mobile disimpan di `docs/screenshots/`.

## Catatan Screenshot
Lampirkan screenshot pada `docs/screenshots/` (atau di README) untuk:
1. PostgreSQL/database dibuat (psql/pgAdmin)
2. `schema.prisma` & hasil `prisma migrate dev`
3. Tabel `laws` di database
4. Pengujian CRUD via REST Client/Postman (POST/GET/PATCH/DELETE)
5. Bukti data tetap ada setelah restart server
6. Tampilan frontend desktop & mobile

## Quality Check (yang dijalankan)
- `npm run build` (backend) — lulus
- `npm test` (backend) — lulus setelah unit test disesuaikan dengan dependency PrismaService
