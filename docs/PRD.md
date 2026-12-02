# PRD — Sistem Pengaduan Mahasiswa (UAS DevOps)

Dec 2, 2026 · @kid

## 1. Ringkasan dan Tujuan

Produk ini adalah aplikasi web **Sistem Pengaduan Mahasiswa**: mahasiswa mengirim pengaduan, admin menanggapi dan memperbarui statusnya. Aplikasinya sengaja sederhana; nilai UAS datang dari proses di sekitarnya, yaitu DevOps, manajemen risiko, CI/CD GitHub, dan analisis bug.

### Tujuan produk

- Mahasiswa dapat menyampaikan keluhan (akademik, fasilitas, administrasi, keuangan, layanan kampus) secara tertulis dan memantau perkembangannya.
- Admin dapat melihat semua pengaduan, memfilternya, mengubah status, dan memberi tanggapan.
- Setiap pengaduan punya jejak status yang jelas: Baru, Diproses, Selesai, atau Ditolak.

### Tujuan akademik (dari soal UAS)

| Materi | Yang harus terbukti di akhir |
| --- | --- |
| DevOps | Siklus Plan, Code, Build, Test, Release, Deploy, Operate, Monitor berjalan nyata, bukan hanya diagram |
| Manajemen risiko | Risiko diidentifikasi, dianalisis, dimitigasi, dan dipantau selama pengerjaan |
| CI/CD dan GitHub | Push dan PR memicu build + test otomatis; merge ke `main` memicu deployment |
| Analisis bug | Bug nyata ditemukan lewat pengujian, dicari akar masalahnya, diperbaiki, dan dijaga regression test |

### Ukuran keberhasilan

Angka di bawah adalah usulan target; kelompok boleh mengubahnya sebelum Fase 1 dimulai.

- Aplikasi berjalan lokal (`docker compose up` atau `npm start`) dan di URL publik.
- CI hijau di `main`; deployment otomatis terbukti minimal satu kali.
- Riwayat repo: minimal 25 commit, 8 PR ter-merge, 3 tag rilis.
- Minimal 12 risiko di risk register dan 6 bug nyata dengan regression test.
- Semua enam output di Bagian 13 selesai.

## 2. Cara Memakai PRD Ini dan Aturan Kerja Agent

Agent mengerjakan PRD ini dari atas ke bawah, fase demi fase, dan hanya berhenti meminta manusia untuk hal yang butuh akun, kredensial, atau keputusan kelompok.

### Persiapan (manusia)

1. Buat repo GitHub kosong, undang semua anggota sebagai collaborator, lalu clone ke komputer yang menjalankan OpenCode.
2. Ekspor dokumen ini ke Markdown dan simpan sebagai `docs/PRD.md` di repo.
3. Pastikan Node.js 20, Git, dan Docker terpasang. GitHub CLI (`gh`) yang sudah login sangat membantu tetapi tidak wajib.
4. Tempel prompt pembuka di bawah ke OpenCode.

### Prompt pembuka untuk OpenCode

```text
Baca docs/PRD.md sampai habis. Mulai dari Fase 1 (Bagian 12) dan kerjakan task satu per satu sesuai urutan.
Buat AGENTS.md lebih dulu dari draf di Lampiran D. Ikuti seluruh aturan kerja di Bagian 2.
Di akhir setiap fase, perbarui docs/PROGRESS.md dan berhenti untuk laporan singkat sebelum lanjut ke fase berikutnya.
```

### Aturan kerja agent

1. Kerjakan per fase dan jangan melompat. Fase dianggap selesai hanya jika exit criteria-nya terpenuhi dan dicentang di `docs/PROGRESS.md`.
2. Satu task = satu branch = satu PR. Setelah commit awal repo, tidak ada push langsung ke `main`.
3. Commit kecil dan bermakna dengan Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `ci:`, `chore:`); deskripsinya Bahasa Indonesia.
4. Jalankan `npm run lint` dan `npm test` sebelum setiap commit. Perubahan perilaku wajib disertai test.
5. Jangan memalsukan apa pun: bug, hasil test, tanggal, bukti, maupun riwayat commit. Jangan force-push, jangan menulis ulang riwayat, jangan memakai identitas author orang lain.
6. Jangan commit secret (`.env`, token, password). Pakai GitHub Secrets dan `.env.example`.
7. Bila butuh sesuatu yang tidak bisa dilakukan agent (membuat repo, login, token, secret, akun deploy, merekam demo), tulis di `docs/BUTUH-MANUSIA.md` beserta langkah persisnya, lalu lanjutkan task lain yang tidak terblokir.
8. UI dan dokumen memakai Bahasa Indonesia; identifier kode memakai Bahasa Inggris.

### Bagian yang hanya bisa dikerjakan manusia

| Kegiatan | Kapan |
| --- | --- |
| Membuat repo, mengundang anggota, mengaktifkan branch protection | Fase 1 |
| Meninjau dan meng-approve PR | Sepanjang proyek |
| Membuat akun Render, mengisi environment variable, menyimpan deploy hook sebagai GitHub Secret | Fase 5 |
| Memasang uptime monitor eksternal | Fase 5 |
| Membuat slide final, berlatih demo, presentasi | Fase 6 |

Agar penilaian kontribusi adil, tiap anggota sebaiknya membuat sebagian commit dan PR atas nama sendiri, serta membaca kode yang ditulis agent sebelum meng-approve.

## 3. Ruang Lingkup

Versi 1.0 mencakup aplikasi pengaduan dengan dua peran, ditambah seluruh artefak DevOps, risiko, CI/CD, dan bug yang diminta UAS. Integrasi kampus dan fitur lanjutan sengaja ditunda.

| Termasuk (in scope) | Tidak termasuk (out of scope) |
| --- | --- |
| Registrasi dan login mahasiswa; admin dibuat lewat seed | Integrasi SSO atau data akademik kampus |
| CRUD pengaduan, status, tanggapan admin | Notifikasi email, WhatsApp, atau push |
| Filter, pencarian, paginasi, dashboard ringkas | Upload lampiran (opsional bila waktu tersisa) |
| Repo GitHub, CI/CD, deployment publik | Aplikasi mobile native, multi-kampus |
| Dokumen risiko, bug, DevOps, laporan, presentasi | Analitik lanjutan, laporan PDF otomatis |

### Asumsi

- Data di aplikasi adalah data demo fiktif; tidak ada data mahasiswa sungguhan.
- Pengguna sedikit (puluhan), satu instance server, tanpa kebutuhan skala.
- Login memakai NIM dan password; akun admin dibuat lewat seed dari environment variable.
- Fitur di luar daftar in-scope hanya dikerjakan bila seluruh Definition of Done (Bagian 15) sudah terpenuhi.

## 4. Pengguna dan Peran

Ada tiga jenis pengguna. Hak akses dipisah tegas karena otorisasi akan menjadi salah satu area utama pengujian bug.

| Peran | Boleh | Tidak boleh |
| --- | --- | --- |
| Tamu | Membuka halaman login dan registrasi | Mengakses data pengaduan apa pun |
| Mahasiswa | Membuat pengaduan; melihat daftar dan detail pengaduan miliknya beserta tanggapan; mengedit dan menghapus pengaduan miliknya selama berstatus Baru | Melihat pengaduan mahasiswa lain; mengubah status; memberi tanggapan |
| Admin | Melihat semua pengaduan; memfilter dan mencari; mengubah status; memberi tanggapan; menghapus pengaduan; melihat dashboard ringkas | Mengedit isi pengaduan mahasiswa |

## 5. Kebutuhan Fungsional

Ada dua belas kebutuhan fungsional (FR-01 sampai FR-12); setiap kebutuhan harus punya minimal satu test otomatis yang membuktikan acceptance criteria-nya.

Kategori pengaduan: Akademik, Fasilitas, Administrasi, Keuangan, Layanan Kampus, Lainnya. Status: Baru, Diproses, Selesai, Ditolak.

| ID | Kebutuhan | Acceptance criteria |
| --- | --- | --- |
| FR-01 | Mahasiswa mendaftar akun | NIM unik 8 sampai 15 digit; nama wajib; password minimal 8 karakter; NIM ganda ditolak dengan 409; password disimpan sebagai hash |
| FR-02 | Pengguna login dan logout | Kredensial benar membuat sesi aktif dan mengarahkan sesuai peran; salah menghasilkan 401 dengan pesan generik; logout menghapus sesi |
| FR-03 | Mahasiswa membuat pengaduan | Judul 5 sampai 100 karakter; deskripsi 20 sampai 1000 karakter; kategori dari daftar; lokasi opsional maksimal 100 karakter; teks berisi spasi saja ditolak; status awal Baru; sukses menghasilkan 201 |
| FR-04 | Melihat daftar pengaduan | Mahasiswa hanya melihat miliknya, admin melihat semua; urut terbaru; 10 per halaman; menampilkan judul, kategori, status, tanggal |
| FR-05 | Melihat detail pengaduan | Menampilkan seluruh isi dan riwayat tanggapan; pengaduan milik orang lain menghasilkan 403; id yang tidak ada menghasilkan 404 |
| FR-06 | Mahasiswa mengedit pengaduan | Hanya pemilik dan hanya saat status Baru; validasi sama dengan FR-03; selain itu 403 atau 409 |
| FR-07 | Menghapus pengaduan | Pemilik saat status Baru, atau admin kapan saja; ada dialog konfirmasi; data hilang dari daftar dan menghasilkan 404 saat diakses; tombol hapus di UI benar-benar bekerja |
| FR-08 | Admin mengubah status | Transisi sah: Baru ke Diproses, Diproses ke Selesai, Baru atau Diproses ke Ditolak; transisi lain menghasilkan 422; alasan wajib saat Ditolak |
| FR-09 | Admin memberi tanggapan | Tanggapan 5 sampai 500 karakter; tersimpan bersama waktu dan nama admin; tampil di halaman detail |
| FR-10 | Filter dan pencarian | Filter status dan kategori; kata kunci mencari di judul dan deskripsi tanpa membedakan huruf besar-kecil; kombinasi filter bekerja |
| FR-11 | Pencegahan duplikat | Pengaduan dengan judul dan deskripsi identik (setelah trim dan huruf kecil) dari pengguna yang sama dalam 24 jam ditolak dengan 409; klik ganda tidak membuat dua data |
| FR-12 | Dashboard admin | Menampilkan jumlah pengaduan per status dan per kategori |

## 6. Spesifikasi Teknis

Stack default adalah Node.js 20 + Express + SQLite dengan frontend statis tanpa build step, dikemas dengan Docker. Pilihan ini sederhana, mudah dites di GitHub Actions, dan bisa di-deploy gratis. Kelompok boleh mengganti pilihan di tabel sebelum Fase 2 dimulai.

&#91;embedded content: arsitektur · 1 container, 2 komponen, 2 pemanggil luar\]

GitHub Actions men-deploy container lewat deploy hook, dan UptimeRobot memeriksa `/health` secara berkala.

### Keputusan teknis

| Aspek | Default | Catatan |
| --- | --- | --- |
| Runtime | Node.js 20 LTS | versi dikunci di `.nvmrc`, CI, dan Dockerfile |
| Backend | Express 4 | REST JSON |
| Database | SQLite via `better-sqlite3` | file `data/app.db`; query selalu berparameter |
| Validasi | `zod` | satu skema per endpoint di `src/validators/` |
| Autentikasi | `express-session` + `bcryptjs` | cookie httpOnly, sameSite lax |
| Keamanan HTTP | `helmet`, `express-rate-limit` | rate limit khusus login |
| Frontend | HTML, CSS, JavaScript murni di `public/` | tanpa framework dan tanpa build |
| Test | Jest + Supertest | coverage lewat `--coverage` |
| Lint dan format | ESLint + Prettier | dijalankan di CI |
| Container | Docker, base image `node:20-slim` | plus `docker-compose.yml` untuk lokal |
| CI/CD | GitHub Actions | detail di Bagian 9 |
| Deploy | Render (web service dari Docker) | alternatif: Railway atau Fly.io |
| Monitoring | `/health`, log JSON, UptimeRobot | detail di Bagian 7 |

Perhatian: filesystem Render paket gratis bersifat sementara, sehingga database SQLite kembali ke data seed setiap redeploy. Ini diterima untuk demo dan dicatat sebagai risiko R-08.

### Struktur repository

```text
pengaduan-mahasiswa/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── Dockerfile
├── docker-compose.yml
├── package.json
├── .env.example
├── .github/
│   ├── workflows/            ci.yml, cd.yml
│   ├── ISSUE_TEMPLATE/       bug_report.md, feature_request.md, risk.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml
├── src/
│   ├── app.js, server.js, config.js
│   ├── db/                   koneksi, skema, seed
│   ├── routes/               auth, complaints, stats, health
│   ├── middleware/           auth, role, error handler
│   ├── services/             logika bisnis
│   └── validators/           skema zod
├── public/                   index.html, css/, js/
├── tests/                    unit/, integration/
├── scripts/                  seed.js, backup.js
└── docs/
    ├── PRD.md, PROGRESS.md, BUTUH-MANUSIA.md, desain.md
    ├── devops.md, ci-cd.md, risk-management.md, bug-analysis.md
    ├── laporan.md, presentasi.md, demo-script.md
    └── evidence/             screenshot dan log bukti
```

### Model data

| Tabel | Kolom |
| --- | --- |
| users | id, nim (unik), nama, password\_hash, role (`mahasiswa` atau `admin`), created\_at |
| complaints | id, user\_id, judul, kategori, deskripsi, lokasi, status, fingerprint, created\_at, updated\_at |
| responses | id, complaint\_id, admin\_id, isi, created\_at |

Kolom `fingerprint` berisi hash dari judul dan deskripsi yang sudah dinormalisasi; dipakai FR-11.

### API

| Method | Endpoint | Akses | Sukses | Error umum |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/register` | Tamu | 201 | 400, 409 |
| POST | `/api/auth/login` | Tamu | 200 | 400, 401 |
| POST | `/api/auth/logout` | Login | 204 | 401 |
| GET | `/api/complaints?status=&kategori=&q=&page=` | Login | 200 | 401 |
| POST | `/api/complaints` | Mahasiswa | 201 | 400, 409 |
| GET | `/api/complaints/:id` | Pemilik atau admin | 200 | 403, 404 |
| PUT | `/api/complaints/:id` | Pemilik | 200 | 400, 403, 404, 409 |
| DELETE | `/api/complaints/:id` | Pemilik atau admin | 204 | 403, 404 |
| PATCH | `/api/complaints/:id/status` | Admin | 200 | 400, 403, 404, 422 |
| POST | `/api/complaints/:id/responses` | Admin | 201 | 400, 403, 404 |
| GET | `/api/stats` | Admin | 200 | 403 |
| GET | `/health` | Publik | 200 | - |

Format error seragam: objek `error` berisi `code` (misalnya `VALIDATION_ERROR`), `message` dalam Bahasa Indonesia, dan `details` (array, opsional). Endpoint `/health` mengembalikan `status`, `uptime`, dan `version` dari `package.json`.

## 7. Materi 1: DevOps

DevOps diterapkan sebagai siklus nyata: setiap dari delapan tahap di gambar UAS punya artefak yang bisa ditunjukkan saat demo.

| Tahap | Praktik di project ini | Bukti | Fase |
| --- | --- | --- | --- |
| Plan | GitHub Issues dan GitHub Projects (kolom Backlog, In Progress, Review, Done); milestone per fase; label `feature`, `bug`, `risk`, `docs` | Screenshot board, daftar Issue | 1 |
| Code | Branch `main` dilindungi, kerja di `feature/*`, `fix/*`, `docs/*`; Conventional Commits; PR dengan review | Riwayat commit dan PR | 2 |
| Build | `npm ci`, `docker build` otomatis di CI | Log GitHub Actions, `Dockerfile` | 4 |
| Test | Jest + Supertest, ESLint, coverage minimal 70% | Artifact coverage di Actions | 3 |
| Release | Tag SemVer `v0.1.0` (MVP), `v0.2.0` (setelah perbaikan bug), `v1.0.0` (final); GitHub Release dengan catatan | Halaman Releases, `CHANGELOG.md` | 5 |
| Deploy | Otomatis dari `main` ke Render, diikuti smoke test | URL publik, log deploy | 5 |
| Operate | Environment variable, seed data, skrip backup, runbook restart dan rollback ke tag sebelumnya | `docs/devops.md` bagian runbook | 5 |
| Monitor | `/health`, log JSON dengan request id, uptime monitor eksternal, badge status CI di README | Screenshot monitor, badge | 5 |

### Umpan balik siklus

DevOps adalah siklus, jadi hasil Monitor harus kembali menjadi Plan. Minimal satu putaran penuh harus terdokumentasi: temuan dari log atau uptime monitor menjadi Issue, diperbaiki lewat PR, lalu dirilis dan dideploy lagi.

### Output

`docs/devops.md` berisi: diagram siklus 8 tahap, tabel di atas yang terisi tautan bukti (Issue, PR, run Actions, rilis), runbook (menjalankan, restart, rollback, backup), dan satu contoh putaran penuh. Screenshot disimpan di `docs/evidence/`.

## 8. Materi 2: Manajemen Risiko

Manajemen risiko dikerjakan sebagai proses berulang (identifikasi, analisis, mitigasi, pantau) dengan risk register yang hidup dan terhubung ke Issue GitHub.

### Proses

1. **Identifikasi.** Minimal 12 risiko dalam lima kategori: Teknis, Proyek, Tim, Keamanan, Operasional.
2. **Analisis.** Skor = Kemungkinan (1 sampai 3) × Dampak (1 sampai 3). Rendah 1 sampai 2, Sedang 3 sampai 4, Tinggi 6 sampai 9.
3. **Mitigasi.** Risiko bernilai 3 ke atas punya tindakan pencegahan, rencana cadangan, pemilik, dan tenggat. Diwujudkan sebagai Issue berlabel `risk`, dan bila bisa sebagai otomatisasi (CI, branch protection).
4. **Pantau.** Register direview di akhir setiap fase. Status tiap risiko: Terbuka, Dimitigasi, Terjadi, Ditutup. Risiko baru dan risiko yang benar-benar terjadi wajib dicatat.

### Risk register awal

Skor di bawah adalah skor sebelum mitigasi. Agent menghitung ulang skor residual setelah mitigasi diterapkan, dan menambahkan kolom pemilik berisi nama anggota.

| ID | Risiko | Kategori | K | D | Skor | Mitigasi |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | Kehilangan kode program | Teknis | 2 | 3 | 6 | Semua kode di GitHub; branch protection; tanpa force-push; tiap anggota punya salinan lokal |
| R-02 | Kesalahan program lolos ke produksi | Teknis | 3 | 3 | 9 | Unit dan integration test; CI wajib hijau sebelum merge; review PR |
| R-03 | Keterlambatan pengerjaan | Proyek | 3 | 2 | 6 | Jadwal per fase dan milestone GitHub; MVP lebih dulu; review mingguan |
| R-04 | Konflik merge antar anggota | Tim | 2 | 2 | 4 | Branch pendek, PR kecil, sering pull dari `main` |
| R-05 | Kontribusi anggota tidak merata atau anggota berhalangan | Tim | 2 | 3 | 6 | Peran jelas; Issue punya assignee; PROGRESS.md mencatat siapa mengerjakan apa |
| R-06 | Secret (token, password) bocor ke repo | Keamanan | 2 | 3 | 6 | `.gitignore` untuk `.env`; GitHub Secrets; secret scanning aktif |
| R-07 | Kerentanan input (XSS, SQL injection) | Keamanan | 2 | 3 | 6 | Query berparameter; escape output; `helmet`; validasi `zod`; test keamanan |
| R-08 | Data hilang saat redeploy (SQLite di filesystem sementara) | Operasional | 3 | 2 | 6 | Seed script; skrip backup; dokumentasikan; opsi volume atau database terkelola |
| R-09 | Layanan deploy gratis tertidur atau down saat demo | Operasional | 3 | 2 | 6 | Demo lokal via Docker sebagai cadangan; rekaman video; buka URL beberapa menit sebelum demo |
| R-10 | Pipeline CI gagal karena versi dependensi | Teknis | 2 | 2 | 4 | `package-lock.json`, Node 20 terkunci, `npm ci`, Dependabot |
| R-11 | Lingkup membengkak | Proyek | 2 | 2 | 4 | Bagian out-of-scope di PRD; fitur baru lewat Issue dan persetujuan kelompok |
| R-12 | Data pribadi pengguna tidak aman | Keamanan | 2 | 3 | 6 | Hash bcrypt; akses berbasis peran; data demo fiktif |
| R-13 | Dokumentasi dan bukti tidak lengkap saat penilaian | Proyek | 2 | 3 | 6 | Checklist output Bagian 13; screenshot per fase di `docs/evidence/` |
| R-14 | Kode buatan agent tidak dipahami anggota | Tim | 3 | 2 | 6 | Setiap PR dibaca dan di-approve manusia; sesi walkthrough sebelum presentasi |

### Output

`docs/risk-management.md` berisi: metodologi dan skala, register lengkap (dengan pemilik, status, skor residual, tautan Issue), matriks 3×3 yang menempatkan ID risiko pada selnya, rencana cadangan untuk tiga risiko tertinggi, log review per fase, serta daftar risiko yang benar-benar terjadi beserta penanganannya. Agent menambah minimal dua risiko baru yang muncul selama pengerjaan.

## 9. Materi 3: CI/CD dan GitHub

Setiap push dan pull request memicu pipeline otomatis; hanya kode yang lulus lint, test, dan build yang boleh masuk ke `main` dan di-deploy.

### Alur kerja Git

1. Buat Issue untuk pekerjaan (dari backlog Fase 1).
2. Buat branch dari `main`: `feature/<nomor>-<slug>`, `fix/<nomor>-<slug>`, atau `docs/<slug>`.
3. Commit kecil dengan Conventional Commits, misalnya `fix: tolak pengaduan dengan judul kosong (#12)`.
4. Push dan buka PR memakai template; isi `Closes #<nomor>`.
5. CI berjalan otomatis: lint, test, build.
6. Minimal satu anggota me-review dan meng-approve.
7. Merge dengan squash ke `main`; branch dihapus otomatis.
8. CD berjalan: deploy ke Render, lalu smoke test pada `/health`.

&#91;embedded content: pipeline CI/CD · 2 gerbang, 2 jalur kegagalan\]

Dua gerbang menjaga produksi: check CI pada PR, lalu smoke test setelah deploy. Kegagalan di gerbang pertama kembali ke penulis; di gerbang kedua memicu rollback ke tag sebelumnya.

### Workflow GitHub Actions

| File | Pemicu | Isi |
| --- | --- | --- |
| `ci.yml` | push ke semua branch; PR ke `main` | Satu job bernama `ci`: checkout, setup Node 20 dengan cache npm, `npm ci`, `npm run lint`, `npm test -- --coverage`, unggah artifact coverage, `docker build` tanpa push |
| `cd.yml` | push ke `main` setelah CI hijau; tag `v*` | Panggil deploy hook Render (secret `RENDER_DEPLOY_HOOK_URL`), tunggu, jalankan smoke test `curl` ke `/health`; untuk tag, buat GitHub Release dengan catatan dari `CHANGELOG.md` |
| `dependabot.yml` | mingguan | Pembaruan dependensi npm dan GitHub Actions |

Semua workflow memakai `permissions: contents: read` sebagai dasar, dan hanya menaikkan izin pada job yang membutuhkannya. `ci.yml` dibuat sederhana sejak awal Fase 2 supaya riwayat commit sejak awal sudah punya bukti CI; Fase 4 menyempurnakannya dan menambah CD.

### Pengaturan repository (manusia atau `gh` CLI)

- Branch protection `main`: wajib PR, wajib status check `ci` lulus, minimal 1 approval, approval lama dibuang bila ada commit baru, tanpa force-push dan tanpa penghapusan.
- Squash merge sebagai satu-satunya mode merge; hapus branch otomatis setelah merge.
- Aktifkan secret scanning dan Dependabot alerts.
- Secrets: `RENDER_DEPLOY_HOOK_URL`, dan URL publik aplikasi sebagai variable `APP_URL` untuk smoke test.

### Syarat bukti repository

Minimal 25 commit, 8 PR ter-merge, 5 branch dengan penamaan sesuai konvensi, dan 3 tag rilis. Bila CI sempat merah selama pengerjaan, jangan dihapus atau disembunyikan: catat di `docs/ci-cd.md` apa penyebabnya dan bagaimana diperbaiki.

### Output

`docs/ci-cd.md` berisi: diagram pipeline, penjelasan tiap workflow, konvensi branch dan commit, pengaturan branch protection (dengan screenshot), tautan ke contoh run hijau dan run merah yang diperbaiki, serta cara rollback ke tag sebelumnya.

## 10. Materi 4: Analisis Bug

Bug yang dianalisis harus bug nyata yang ditemukan lewat pengujian, dengan jejak lengkap dari temuan sampai regression test. Daftar bug karangan tidak diterima.

### Strategi tiga iterasi

1. **Iterasi 1, rilis `v0.1.0` (MVP).** Bangun semua FR dengan happy path dan validasi dasar. Hardening (anti-duplikat FR-11, otorisasi kasus tepi, transisi status ketat, sanitasi output) sengaja dijadwalkan setelah pengujian, dan dicantumkan sebagai Known Limitations di rilis dan README.
2. **Iterasi 2, pengujian.** Jalankan test otomatis dan pengujian eksploratif terhadap tabel kelas bug di bawah. Setiap temuan menjadi Issue berlabel `bug`.
3. **Iterasi 3, rilis `v0.2.0`.** Perbaiki bug dengan alur per bug di bawah, tambahkan regression test, dan rilis.

Agent tidak boleh menyisipkan bug dengan sengaja. Laporan wajib menyebut bahwa `v0.1.0` adalah MVP tanpa hardening, bukan seolah bug muncul tak terduga. Bila satu kelas pengujian tidak menemukan apa pun, tulis "tidak ditemukan"; bila total bug nyata kurang dari 6, laporkan jumlah sebenarnya.

### Kelas bug yang diuji

| Kelas | Cara uji | Contoh temuan yang mungkin |
| --- | --- | --- |
| Validasi input | Kirim kosong, hanya spasi, terlalu panjang, karakter khusus | Data kosong dapat disimpan |
| Fungsi CRUD | Edit, hapus, ubah status lewat UI dan API | Tombol hapus tidak berfungsi |
| Duplikasi | Kirim dua kali cepat, klik ganda | Data ganda tersimpan |
| Otorisasi | Mahasiswa membuka atau mengubah data orang lain; mahasiswa memanggil API admin | Detail pengaduan orang lain bisa dibuka |
| Keamanan input | Judul berisi tag script; string SQL injection | Script tereksekusi di halaman |
| Transisi status | Selesai ke Baru, status tidak dikenal | Status mundur diterima |
| Paginasi dan filter | Halaman 0 atau negatif, kata kunci kosong, kombinasi filter | Halaman kosong atau error 500 |
| Persistensi | Restart server lalu cek data | Data hilang karena path database salah |
| UI dan kegunaan | Layar 360 px, pesan error, tombol tanpa respons | Tampilan rusak di ponsel |

### Alur per bug

1. Temukan dan reproduksi bug; catat langkah, hasil yang diharapkan, dan hasil sebenarnya.
2. Buat Issue berlabel `bug` dengan tingkat keparahan: Kritis (data hilang atau celah keamanan), Tinggi (fitur utama gagal), Sedang (fitur sebagian gagal), Rendah (kosmetik).
3. Analisis akar masalah dengan teknik 5 Why singkat.
4. Tulis test yang gagal (merah) yang membuktikan bug.
5. Perbaiki di branch `fix/<nomor>-<slug>`.
6. Pastikan test hijau dan seluruh suite tetap lulus.
7. Buka PR dengan `Fixes #<nomor>`.
8. Catat di `docs/bug-analysis.md`.

### Output

`docs/bug-analysis.md` berisi: metodologi dan catatan strategi iterasi, ringkasan angka (jumlah bug per tingkat keparahan dan per kelas), tabel ringkas berformat **Bug | Penyebab | Solusi** seperti di gambar UAS, rincian tiap bug (ID, langkah reproduksi, expected vs actual, akar masalah, perbaikan, tautan Issue dan PR, nama regression test), dan pelajaran yang diperoleh.

## 11. Kebutuhan Non-Fungsional

Kualitas diukur lewat pemeriksaan otomatis di CI bila memungkinkan; sisanya lewat checklist manual yang dicatat di `docs/PROGRESS.md`.

| Aspek | Persyaratan | Cara verifikasi |
| --- | --- | --- |
| Keamanan | Password di-hash bcrypt (cost minimal 10); cookie httpOnly dan sameSite; `helmet` aktif; rate limit login 10 percobaan per menit per IP; query berparameter; semua teks pengguna ditampilkan dengan `textContent` atau di-escape | Test integrasi dan review PR |
| Kualitas kode | ESLint tanpa error; format Prettier; fungsi pendek dan bernama jelas | Job lint di CI |
| Pengujian | Coverage baris minimal 70%; setiap FR punya minimal satu test | Ambang coverage di CI |
| Performa | Respons API di bawah 500 ms untuk 1.000 pengaduan seed di lingkungan lokal | Pengukuran manual, dicatat di laporan |
| Kegunaan | UI Bahasa Indonesia; responsif dari 360 px sampai 1280 px; pesan error jelas; konfirmasi sebelum hapus | Checklist manual |
| Aksesibilitas dasar | Label pada setiap field; kontras teks cukup; bisa dioperasikan dengan keyboard | Checklist manual |
| Portabilitas | Berjalan dengan `docker compose up` atau `npm start` tanpa langkah tersembunyi | README diikuti dari nol |
| Observabilitas | Log request berformat JSON dengan request id; `/health` | Pengecekan manual dan smoke test |
| Dokumentasi | README berisi instalasi, menjalankan, test, deploy, dan badge CI | Review |

### Arah tampilan

Tampilan harus modern dan rapi, bukan template generik: hierarki tipografi jelas, kartu pengaduan dengan lencana status berwarna, serta animasi dan interaksi halus (transisi halaman, hover, toast konfirmasi) tanpa mengorbankan kecepatan. Semuanya memakai HTML, CSS, dan JavaScript murni di `public/`.

## 12. Alur Pengerjaan Agent

Pekerjaan dibagi menjadi enam fase mengikuti "Alur Project" di gambar UAS; setiap fase punya task berurutan dan exit criteria yang harus terpenuhi sebelum lanjut. Satu perbedaan sengaja: CI dasar dipasang di awal Fase 2, bukan menunggu Fase 4, agar seluruh riwayat commit sudah dijaga pipeline.

| Fase | Nama | Milestone | Rilis | Materi utama |
| --- | --- | --- | --- | --- |
| 1 | Perencanaan dan Desain | M1 | - | DevOps (Plan), Risiko |
| 2 | Implementasi | M2 | `v0.1.0` | DevOps (Code, Build) |
| 3 | Pengujian dan Analisis Bug | M3 | `v0.2.0` | Bug, DevOps (Test) |
| 4 | CI/CD GitHub | M4 | - | CI/CD |
| 5 | Deployment | M5 | `v1.0.0` | DevOps (Release sampai Monitor) |
| 6 | Evaluasi dan Laporan | M6 | - | Semua materi |

### Fase 1: Perencanaan dan Desain

- T1.1 Commit awal di `main`: `README.md`, `.gitignore`, `.nvmrc`, `docs/PRD.md`, `AGENTS.md`, `docs/PROGRESS.md`, `docs/BUTUH-MANUSIA.md`. Ini satu-satunya commit langsung ke `main`.
- T1.2 Tambahkan template Issue dan PR di `.github/`.
- T1.3 Buat label, milestone M1 sampai M6, dan Issue untuk setiap FR dan setiap dokumen output (lewat `gh` bila tersedia; bila tidak, tulis `docs/issues-backlog.md` untuk dibuat manual).
- T1.4 Tulis `docs/desain.md`: sketsa halaman (login, daftar, form, detail, admin), ERD dalam Mermaid, dan diagram status pengaduan.
- T1.5 Tulis `docs/risk-management.md` versi 1 dengan R-01 sampai R-14 beserta skornya.
- T1.6 Tulis instruksi branch protection di `docs/BUTUH-MANUSIA.md`.
- **Exit:** Issue dan milestone ada, desain dan register v1 ter-merge lewat PR, branch protection aktif.

### Fase 2: Implementasi (rilis `v0.1.0`)

- T2.1 Scaffold Express, struktur folder, ESLint, Prettier, skrip `dev`, `start`, `lint`, `test`; `ci.yml` dasar (lint dan test).
- T2.2 Lapisan database: skema, koneksi, `scripts/seed.js` (admin dan data demo fiktif).
- T2.3 Autentikasi dan middleware peran (FR-01, FR-02).
- T2.4 Pengaduan: buat, daftar, detail, edit, hapus, status, tanggapan, filter, dashboard (FR-03 sampai FR-10, FR-12) dengan validasi dasar.
- T2.5 Frontend sesuai `docs/desain.md`.
- T2.6 Endpoint `/health` dan log JSON.
- T2.7 `Dockerfile` dan `docker-compose.yml`.
- T2.8 Tulis README (cara menjalankan, Known Limitations), `CHANGELOG.md`, tag `v0.1.0`.
- **Exit:** `npm start` dan `docker compose up` berjalan; semua FR kecuali FR-11 bekerja di happy path; CI dasar hijau.

### Fase 3: Pengujian dan Analisis Bug (rilis `v0.2.0`)

- T3.1 Tulis suite test unit dan integrasi untuk happy path dan kasus tepi; aktifkan coverage.
- T3.2 Pengujian eksploratif berdasarkan tabel kelas bug (Bagian 10); catat tiap temuan sebagai Issue.
- T3.3 Perbaiki tiap bug dengan alur 8 langkah; kerjakan FR-11 sebagai bagian hardening.
- T3.4 Susun `docs/bug-analysis.md`.
- T3.5 Perbarui risk register: skor residual, risiko yang terjadi.
- T3.6 Perbarui `CHANGELOG.md`, tag `v0.2.0`.
- **Exit:** semua bug Kritis dan Tinggi tertutup; coverage minimal 70%; `docs/bug-analysis.md` lengkap.

### Fase 4: CI/CD GitHub

- T4.1 Sempurnakan `ci.yml`: cache npm, artifact coverage, `docker build`, ambang coverage.
- T4.2 Tulis `cd.yml` (deploy hook, smoke test, GitHub Release pada tag); simpan sebagai PR meski secret belum ada.
- T4.3 Tambahkan `dependabot.yml` dan badge status CI di README.
- T4.4 Dokumentasikan satu PR nyata yang sempat diblokir check CI merah lalu diperbaiki; bila tidak pernah terjadi, tulis apa adanya dan jangan direkayasa.
- T4.5 Tulis `docs/ci-cd.md`.
- **Exit:** CI hijau di `main`; branch protection mewajibkan check `ci`; `cd.yml` siap menunggu secret.

### Fase 5: Deployment (rilis `v1.0.0`)

- T5.1 Tulis panduan langkah demi langkah membuat service Render dan mengisi environment variable (dilakukan manusia).
- T5.2 Jalankan `cd.yml` dari `main`; verifikasi smoke test dan URL publik.
- T5.3 Pasang monitoring: uptime monitor pada `/health`, badge; uji rollback dengan men-deploy tag sebelumnya.
- T5.4 Lengkapi `docs/devops.md` dengan bukti di `docs/evidence/` dan satu putaran penuh Monitor ke Plan.
- T5.5 Tag `v1.0.0` dan GitHub Release.
- **Exit:** URL publik berfungsi; deploy otomatis dari `main` terbukti minimal sekali; rollback terdokumentasi.

### Fase 6: Evaluasi dan Laporan

- T6.1 Finalisasi risk register: skor residual, risiko yang terjadi, pelajaran.
- T6.2 Tulis `docs/laporan.md`: Pendahuluan, Perancangan, Implementasi, DevOps, Manajemen Risiko, CI/CD, Analisis Bug, Hasil dan Evaluasi, Kesimpulan.
- T6.3 Tulis `docs/presentasi.md` dan `docs/demo-script.md` (Bagian 14).
- T6.4 Audit akhir: jalankan checklist Definition of Done, pindai repo untuk secret, cek semua tautan.
- T6.5 Tulis retrospektif singkat (yang berjalan baik, kendala, perbaikan).
- **Exit:** seluruh Definition of Done (Bagian 15) terpenuhi.

## 13. Output yang Dihasilkan

Enam output di gambar UAS dipetakan ke file konkret dengan kriteria penerimaan yang bisa diperiksa satu per satu.

| # | Output UAS | Lokasi | Kriteria penerimaan |
| --- | --- | --- | --- |
| 1 | Aplikasi sederhana yang dapat dijalankan | Root repo; URL publik | FR-01 sampai FR-12 bekerja; README bisa diikuti dalam 5 langkah; ada seed admin dan data demo |
| 2 | Repository GitHub dengan riwayat commit, branch, dan workflow CI/CD | Repo GitHub | Minimal 25 commit, 8 PR ter-merge, branch sesuai konvensi; `ci.yml` dan `cd.yml`; branch protection aktif; tag `v0.1.0`, `v0.2.0`, `v1.0.0` |
| 3 | Dokumen manajemen risiko | `docs/risk-management.md` | Minimal 12 risiko; skala dan skor; mitigasi dan rencana cadangan; review per fase; risiko yang terjadi |
| 4 | Laporan analisis dan perbaikan bug | `docs/bug-analysis.md` | Minimal 6 bug nyata (atau jumlah sebenarnya, ditulis jujur); tabel Bug, Penyebab, Solusi; tautan Issue dan PR; regression test |
| 5 | Dokumentasi penerapan DevOps | `docs/devops.md` dan `docs/ci-cd.md` | Delapan tahap dipetakan ke bukti; runbook; rollback; satu putaran penuh Monitor ke Plan |
| 6 | Presentasi dan demonstrasi aplikasi | `docs/presentasi.md`, `docs/demo-script.md` | Outline slide; skrip demo maksimal 10 menit; cadangan demo lokal dan rekaman |

Laporan akhir `docs/laporan.md` menyatukan semuanya dan menjadi bahan utama bagi dosen penilai; tiap bab mengutip dokumen di atas dan menautkan buktinya.

## 14. Presentasi dan Demo

Usulan durasi sekitar 15 menit (7 menit slide, 8 menit demo langsung) dengan pembagian bicara merata antar anggota; sesuaikan dengan arahan dosen. Agent menyiapkan outline dan skrip; manusia membuat slide final dan berlatih.

### Outline slide

1. Judul dan anggota kelompok.
2. Masalah dan tujuan aplikasi.
3. Gambaran aplikasi (tangkapan layar).
4. Arsitektur dan stack.
5. DevOps: siklus 8 tahap dan buktinya.
6. Manajemen risiko: tiga risiko teratas, mitigasinya, dan risiko yang benar-benar terjadi.
7. CI/CD: diagram pipeline dan contoh run Actions.
8. Analisis bug: tiga bug paling menarik, sebelum dan sesudah.
9. Demo langsung.
10. Hasil, pelajaran, dan rencana lanjutan.
11. Penutup dan tanya jawab.

### Skenario demo

| Menit | Aksi | Yang ditunjukkan |
| --- | --- | --- |
| 0 sampai 1 | Buka URL publik, daftar atau login sebagai mahasiswa | Aplikasi berjalan di produksi |
| 1 sampai 3 | Buat pengaduan; coba kirim form kosong | Validasi (perbaikan bug data kosong) |
| 3 sampai 4 | Kirim pengaduan yang sama dua kali | Pencegahan duplikat (FR-11) |
| 4 sampai 5 | Login admin, ubah status, beri tanggapan | Alur admin dan peran |
| 5 sampai 6 | Buka GitHub: riwayat commit, PR dengan CI hijau | Repository dan CI |
| 6 sampai 7 | Ubah satu teks kecil, push lewat PR, merge | Pipeline sampai deploy otomatis |
| 7 sampai 8 | Tunjukkan risk register dan `docs/bug-analysis.md` | Dokumen risiko dan bug |

Rencana cadangan: jalankan `docker compose up` lokal di laptop yang sama, siapkan rekaman video demo, dan buka URL publik beberapa menit sebelum mulai agar layanan tidak tertidur. Perubahan pada menit 6 sampai 7 sudah diuji sebelumnya dan hanya berupa teks kecil.

## 15. Definition of Done

Proyek dinyatakan selesai hanya bila seluruh butir berikut tercentang dan buktinya (tautan atau screenshot) tercatat di `docs/PROGRESS.md`.

- [ ] FR-01 sampai FR-12 lulus acceptance criteria masing-masing
- [ ] `npm run lint` dan `npm test` hijau; coverage minimal 70%
- [ ] CI hijau di `main` dan badge tampil di README
- [ ] Aplikasi berjalan di URL publik; `/health` mengembalikan 200
- [ ] Branch protection aktif; tidak ada commit langsung ke `main` selain commit awal
- [ ] Minimal 25 commit, 8 PR ter-merge, dan tag `v0.1.0`, `v0.2.0`, `v1.0.0`
- [ ] `docs/risk-management.md` lengkap: minimal 12 risiko, review tiap fase, risiko yang terjadi dicatat
- [ ] `docs/bug-analysis.md` lengkap: bug nyata dengan akar masalah, perbaikan, dan regression test
- [ ] `docs/devops.md` dan `docs/ci-cd.md` lengkap dengan bukti di `docs/evidence/`
- [ ] `docs/laporan.md`, `docs/presentasi.md`, dan `docs/demo-script.md` selesai
- [ ] README lengkap: instalasi, menjalankan, test, deploy, Known Limitations
- [ ] Tidak ada secret di repo maupun di riwayat commit
- [ ] Setiap anggota punya commit atau PR atas namanya dan sudah mengikuti walkthrough kode
- [ ] Demo sudah dilatih sekali penuh, termasuk skenario cadangan

## 16. Lampiran: Template untuk Agent

Template berikut disalin agent ke repo pada Fase 1 dan 2, lalu disesuaikan seperlunya.

### Lampiran A: Template Issue bug (`.github/ISSUE_TEMPLATE/bug_report.md`)

```markdown
---
name: Laporan Bug
about: Laporkan bug yang ditemukan saat pengujian
labels: bug
---

## Ringkasan
(satu kalimat)

## Tingkat keparahan
Kritis / Tinggi / Sedang / Rendah

## Langkah reproduksi
1.
2.
3.

## Hasil yang diharapkan

## Hasil sebenarnya

## Lingkungan
Versi atau tag, browser, lokal atau produksi

## Dugaan penyebab
(diisi saat analisis akar masalah)

## Bukti
Screenshot atau log
```

### Lampiran B: Template PR (`.github/PULL_REQUEST_TEMPLATE.md`)

```markdown
## Ringkasan perubahan

## Jenis perubahan
feat / fix / docs / test / ci / chore

## Issue terkait
Closes #

## Cara menguji

## Checklist
- [ ] npm run lint dan npm test hijau
- [ ] Ada test untuk perubahan perilaku
- [ ] Dokumen terkait diperbarui
- [ ] Tidak ada secret di diff
```

### Lampiran C: Kerangka `ci.yml`

```yaml
name: CI
on:
  push:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage
      - run: docker build -t pengaduan-mahasiswa:ci .
```

Nama job `ci` dipakai sebagai status check wajib di branch protection.

### Lampiran D: Draf `AGENTS.md`

```markdown
# AGENTS.md

Proyek: Sistem Pengaduan Mahasiswa (UAS DevOps). Spesifikasi lengkap ada di docs/PRD.md; baca sebelum bekerja.

## Aturan
- Kerjakan per fase sesuai PRD Bagian 12 dan catat status di docs/PROGRESS.md.
- Satu task = satu branch (feature/*, fix/*, docs/*) = satu PR. Jangan push langsung ke main.
- Commit memakai Conventional Commits (feat:, fix:, test:, docs:, ci:, chore:) dengan deskripsi Bahasa Indonesia.
- Jalankan npm run lint dan npm test sebelum commit.
- Jangan commit secret, jangan force-push, jangan memalsukan bug, hasil test, atau bukti.
- Butuh akun, token, atau keputusan manusia: tulis di docs/BUTUH-MANUSIA.md lalu lanjutkan task lain.
- UI dan dokumen Bahasa Indonesia; identifier kode Bahasa Inggris.

## Perintah
- npm run dev, npm start, npm run lint, npm test
- docker compose up
```

### Lampiran E: Format `docs/PROGRESS.md`

```markdown
# Progress

## Fase 1: Perencanaan dan Desain
- Status: belum mulai / berjalan / selesai
- Task selesai: T1.1 (PR #1), T1.2 (PR #2)
- Exit criteria: [ ] ... [ ] ...
- Keputusan dan catatan:
- Risiko baru:
- Butuh manusia: lihat docs/BUTUH-MANUSIA.md
```
