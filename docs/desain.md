# Desain

Sistem Pengaduan Mahasiswa. Stack: Node.js 20 + Express + SQLite (`better-sqlite3`), frontend statis HTML/CSS/JS di `public/` tanpa build, Docker. UI dan dokumen Bahasa Indonesia; identifier kode Bahasa Inggris.

## Peran

| Peran | Boleh | Tidak boleh |
| --- | --- | --- |
| Tamu | Halaman login dan registrasi | Data pengaduan apa pun |
| Mahasiswa | Buat pengaduan; lihat daftar & detail miliknya + tanggapan; edit & hapus miliknya selama status Baru | Lihat pengaduan orang lain; ubah status; memberi tanggapan |
| Admin | Lihat semua; filter & cari; ubah status; beri tanggapan; hapus; dashboard ringkas | Mengedit isi pengaduan mahasiswa |

Admin dibuat lewat seed dari environment variable. Registrasi publik selalu membuat role `mahasiswa`. Login memakai NIM + password; password bcrypt. Cookie sesi httpOnly, sameSite lax. (PRD Bagian 3, 4, 6.)

## Sketsa halaman

### 1. Login (`/login`)
- Form: NIM, password. Tombol "Masuk". Tautan ke halaman registrasi.
- Pesan error generik pada kredensial salah (401). Label tiap field. Responsif 360px.
- Setelah login mengarahkan sesuai peran: mahasiswa → daftar miliknya; admin → dashboard/admin.

### 2. Registrasi (`/register`)
- Form: NIM (8–15 digit, unik), nama (wajib), password (min 8 karakter). Tombol "Daftar".
- Pesan validasi inline + ringkasan error. NIM ganda → 409. Sukses → login otomatis atau arahkan ke login.

### 3. Daftar pengaduan (`/` mahasiswa; `/admin` admin)
- Mahasiswa: hanya pengaduan miliknya. Admin: semua pengaduan.
- Tiap kartu pengaduan: judul, kategori, status berwarna (lencana), tanggal. Urut terbaru. 10 per halaman + kontrol paginasi.
- Admin: filter status + kategori, kotak pencarian kata kunci (judul & deskripsi, tidak peka huruf besar-kecil), kombinasi filter; tautan dashboard.
- Tombol "Buat pengaduan" (mahasiswa). Tombol hapus dengan dialog konfirmasi.
- Panel dashboard admin (FR-12): jumlah per status + per kategori.

### 4. Form pengaduan (`/pengaduan/baru`, `/pengaduan/:id/edit`)
- Field: judul (5–100 karakter), kategori (dropdown 6 pilihan), deskripsi (20–1000 karakter), lokasi opsional (maks 100 karakter).
- Kategori: Akademik, Fasilitas, Administrasi, Keuangan, Layanan Kampus, Lainnya.
- Teks berisi spasi saja ditolak. Validasi sama untuk create & edit (FR-03/FR-06). Edit hanya pemilik & status Baru.
- Anti-duplikat FR-11 (fase hardening): pesan bila duplikat dalam 24 jam → 409. Cegah klik ganda.
- Tombol simpan + batal. Toast konfirmasi. Error jelas.

### 5. Detail pengaduan (`/pengaduan/:id`)
- Seluruh isi: judul, kategori, status, lokasi, deskripsi, tanggal dibuat/diperbarui, pemilik (admin).
- Riwayat tanggapan admin (isi, waktu, nama admin) terurut. Pengaduan orang lain → 403; id tidak ada → 404.
- Mahasiswa: tombol edit/hapus bila Baru. Admin: form ubah status + form tanggapan + tombol hapus.
- Ubah status (FR-08): hanya transisi sah; saat Ditolak wajib alasan. Tanggapan 5–500 karakter (FR-09).

## Diagram status pengaduan

Status awal `Baru`. Transisi sah hanya:

```mermaid
stateDiagram-v2
    [*] --> Baru
    Baru --> Diproses
    Baru --> Ditolak: alasan wajib
    Diproses --> Selesai
    Diproses --> Ditolak: alasan wajib
    Selesai --> [*]
    Ditolak --> [*]
```

- `Baru → Diproses`
- `Diproses → Selesai`
- `Baru → Ditolak` (alasan wajib)
- `Diproses → Ditolak` (alasan wajib)
- Transisi lain (termasuk `Selesai→Baru`, `Ditolak→*`, `Selesai→Diproses`, status tidak dikenal) → **422**.
- Hanya admin yang boleh mengubah status. Mahasiswa edit isi hanya saat `Baru`. (FR-08, PRD Bagian 4.)

## Model data (ERD)

```mermaid
erDiagram
    users ||--o{ complaints : "membuat"
    users ||--o{ responses : "admin memberi"
    complaints ||--o{ responses : "memiliki"
    users {
        integer id PK
        text nim UK
        text nama
        text password_hash
        text role
        text created_at
    }
    complaints {
        integer id PK
        integer user_id FK
        text judul
        text kategori
        text deskripsi
        text lokasi
        text status
        text fingerprint
        text created_at
        text updated_at
    }
    responses {
        integer id PK
        integer complaint_id FK
        integer admin_id FK
        text isi
        text created_at
    }
```

- `users.role`: `mahasiswa` atau `admin`. `nim` unik.
- `complaints.status`: `Baru`, `Diproses`, `Selesai`, `Ditolak`. `kategori` dari daftar 6. Status awal `Baru`.
- `fingerprint`: hash dari judul + deskripsi ternormalisasi (trim + huruf kecil); dipakai pencegahan duplikat FR-11.
- `responses.admin_id` menunjuk `users.id` admin. (PRD Bagian 6 model data.)

## API (ringkas, PRD Bagian 6)

| Method | Endpoint | Akses |
| --- | --- | --- |
| POST | `/api/auth/register` | Tamu |
| POST | `/api/auth/login` | Tamu |
| POST | `/api/auth/logout` | Login |
| GET | `/api/complaints?status=&kategori=&q=&page=` | Login |
| POST | `/api/complaints` | Mahasiswa |
| GET | `/api/complaints/:id` | Pemilik atau admin |
| PUT | `/api/complaints/:id` | Pemilik |
| DELETE | `/api/complaints/:id` | Pemilik atau admin |
| PATCH | `/api/complaints/:id/status` | Admin |
| POST | `/api/complaints/:id/responses` | Admin |
| GET | `/api/stats` | Admin |
| GET | `/health` | Publik |

Format error seragam `{ error: { code, message, details? } }`, pesan Bahasa Indonesia. `/health` mengembalikan `status`, `uptime`, `version`. Semua query berparameter; teks pengguna ditampilkan dengan `textContent` atau di-escape.
