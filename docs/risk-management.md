# Manajemen Risiko

Versi 1 (Fase 1). Proses berulang: **Identifikasi → Analisis → Mitigasi → Pantau**. Register direview di akhir setiap fase; risiko baru dan risiko yang benar-benar terjadi wajib dicatat. Status tiap risiko: `Terbuka`, `Dimitigasi`, `Terjadi`, `Ditutup`. (PRD Bagian 8.)

## Metodologi dan skala

- **Identifikasi.** Minimal 12 risiko dalam lima kategori: Teknis, Proyek, Tim, Keamanan, Operasional.
- **Analisis.** `Skor = Kemungkinan (K) × Dampak (D)`, K dan D masing-masing 1 sampai 3.
  - **Rendah** 1 sampai 2
  - **Sedang** 3 sampai 4
  - **Tinggi** 6 sampai 9
- **Skor di tabel = skor sebelum mitigasi.** `Skor residual` = skor setelah mitigasi diterapkan. Di Fase 1 mitigasi kebanyakan belum aktif (CI, branch protection, secret scanning); angka residual di bawah **estimasi**, ditetapkan ulang di akhir Fase 3 (T3.5) dan difinalkan Fase 6 (T6.1). Jangan menganggap residual sudah terverifikasi.
- **Mitigasi.** Risiko bernilai 3 ke atas punya tindakan pencegahan, rencana cadangan, pemilik, dan tenggat. Diwujudkan sebagai Issue berlabel `risk`, dan bila bisa sebagai otomatisasi (CI, branch protection).
- **Pemilik.** `TBD` = nama anggota kelompok diisi manusia (lihat docs/BUTUH-MANUSIA.md). Agent tidak mengarang nama.
- **Tautan Issue.** Issue berlabel `risk` dibuat manusia atau via `gh` dari docs/issues-backlog.md (T1.3); nomor Issue diisi saat dibuat. Saat ini acuan `docs/issues-backlog.md`.

## Register risiko (R-01 sampai R-14)

Skor awal dari PRD Bagian 8. Semua status awal `Terbuka`.

| ID | Risiko | Kategori | K | D | Skor | Mitigasi | Pemilik | Status | Skor residual | Tautan Issue |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | Kehilangan kode program | Teknis | 2 | 3 | 6 | Semua kode di GitHub; branch protection; tanpa force-push; tiap anggota punya salinan lokal | TBD | Terbuka | ~2 (setelah branch protection aktif; estimasi) | docs/issues-backlog.md |
| R-02 | Kesalahan program lolos ke produksi | Teknis | 3 | 3 | 9 | Unit dan integration test; CI wajib hijau sebelum merge; review PR | TBD | Terbuka | ~4 (setelah CI + review; estimasi) | docs/issues-backlog.md |
| R-03 | Keterlambatan pengerjaan | Proyek | 3 | 2 | 6 | Jadwal per fase dan milestone GitHub; MVP lebih dulu; review mingguan | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |
| R-04 | Konflik merge antar anggota | Tim | 2 | 2 | 4 | Branch pendek, PR kecil, sering pull dari `main` | TBD | Terbuka | ~2 (estimasi) | docs/issues-backlog.md |
| R-05 | Kontribusi anggota tidak merata atau anggota berhalangan | Tim | 2 | 3 | 6 | Peran jelas; Issue punya assignee; PROGRESS.md mencatat siapa mengerjakan apa | TBD | Terbuka | ~4 (estimasi) | docs/issues-backlog.md |
| R-06 | Secret (token, password) bocor ke repo | Keamanan | 2 | 3 | 6 | `.gitignore` untuk `.env`; GitHub Secrets; secret scanning aktif; tidak commit secret | TBD | Terbuka | ~2 (setelah secret scanning; estimasi) | docs/issues-backlog.md |
| R-07 | Kerentanan input (XSS, SQL injection) | Keamanan | 2 | 3 | 6 | Query berparameter; escape output / `textContent`; `helmet`; validasi `zod`; test keamanan | TBD | Terbuka | ~2 (estimasi) | docs/issues-backlog.md |
| R-08 | Data hilang saat redeploy (SQLite di filesystem sementara) | Operasional | 3 | 2 | 6 | Seed script; skrip backup; dokumentasikan; opsi volume atau database terkelola | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |
| R-09 | Layanan deploy gratis tertidur atau down saat demo | Operasional | 3 | 2 | 6 | Demo lokal via Docker sebagai cadangan; rekaman video; buka URL beberapa menit sebelum demo | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |
| R-10 | Pipeline CI gagal karena versi dependensi | Teknis | 2 | 2 | 4 | `package-lock.json`, Node 20 terkunci (`.nvmrc`, CI, Dockerfile), `npm ci`, Dependabot | TBD | Terbuka | ~2 (estimasi) | docs/issues-backlog.md |
| R-11 | Lingkup membengkak | Proyek | 2 | 2 | 4 | Bagian out-of-scope di PRD; fitur baru lewat Issue dan persetujuan kelompok | TBD | Terbuka | ~2 (estimasi) | docs/issues-backlog.md |
| R-12 | Data pribadi pengguna tidak aman | Keamanan | 2 | 3 | 6 | Hash bcrypt; akses berbasis peran; data demo fiktif | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |
| R-13 | Dokumentasi dan bukti tidak lengkap saat penilaian | Proyek | 2 | 3 | 6 | Checklist output Bagian 13; screenshot per fase di `docs/evidence/` | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |
| R-14 | Kode buatan agent tidak dipahami anggota | Tim | 3 | 2 | 6 | Setiap PR dibaca dan di-approve manusia; sesi walkthrough sebelum presentasi | TBD | Terbuka | ~3 (estimasi) | docs/issues-backlog.md |

Catatan: PRD awalnya menyebut minimal 12 risiko; PRD versi ini memuat R-01 sampai R-14. Agent menambahkan minimal dua risiko baru yang muncul selama pengerjaan (dicatat pada review fase berikutnya).

## Matriks 3×3 (skor sebelum mitigasi)

Sel berisi ID risiko. Kemungkinan (baris) × Dampak (kolom).

| K \ D | 1 (Rendah) | 2 (Sedang) | 3 (Tinggi) |
| --- | --- | --- | --- |
| **3 (Sering)** | — | R-03, R-08, R-09 | R-02 |
| **2 (Mungkin)** | — | R-01, R-04, R-10, R-11 | R-05, R-06, R-07, R-12, R-13, R-14 |
| **1 (Jarang)** | — | — | — |

## Rencana cadangan tiga risiko tertinggi (draft, dilengkapi bertahap)

Skor tertinggi saat ini: **R-02 (9)**, lalu skor 6. Urutan prioritas mitigasi:

1. **R-02 Kesalahan program lolos ke produksi (9).**
   - Pencegahan: unit + integration test; coverage minimal 70%; CI wajib hijau sebelum merge; review PR minimal satu approval.
   - Rencana cadangan: rollback ke tag sebelumnya (PRD Bagian 9); smoke test `/health` setelah deploy; demo lokal `docker compose up`.
   - Pemilik: TBD. Tenggat: sebelum rilis `v0.1.0` / `v1.0.0`.
2. **R-08 Data hilang saat redeploy (6).**
   - Pencegahan: `scripts/seed.js`; `scripts/backup.js`; dokumentasi; data demo fiktif.
   - Rencana cadangan: restore dari backup; volume persisten atau database terkelola; catat sebagai Known Limitation R-08 bila SQLite di filesystem sementara.
   - Pemilik: TBD. Tenggat: Fase 5.
3. **R-09 Layanan deploy gratis tertidur atau down saat demo (6).**
   - Pencegahan: buka URL beberapa menit sebelum demo; uptime monitor `/health`.
   - Rencana cadangan: `docker compose up` lokal; rekaman video demo.
   - Pemilik: TBD. Tenggat: Fase 5 sebelum demo.

## Log review per fase

| Fase | Tanggal | Perubahan register | Risiko baru | Risiko terjadi | Catatan |
| --- | --- | --- | --- | --- | --- |
| Fase 1 | (saat dibuat) | Register v1 R-01…R-14 dari PRD; kolom pemilik/status/residual/Issue ditambahkan; pemilik TBD; residual estimasi | — | — | `gh` tidak terpasang → backlog manual docs/issues-backlog.md; branch protection belum aktif (manusia); push ke `main` untuk commit awal hanya T1.1 |

(Review berikutnya di akhir tiap fase: perbarui status, skor residual, tambah risiko baru + risiko yang terjadi.)

## Risiko baru

(diisi selama pengerjaan; minimal dua risiko baru PRD Bagian 8.)

## Risiko yang benar-benar terjadi

(diisi bila terjadi; beserta penanganan. `v0.1.0` adalah MVP tanpa hardening — PRD Bagian 10.)
