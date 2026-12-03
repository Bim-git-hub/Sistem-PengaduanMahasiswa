# Progress

## Fase 1: Perencanaan dan Desain
- Status: **selesai**. Semua task T1.1–T1.6 + PR ter-merge + T1.3 + branch protection `main` aktif (diverifikasi via API).
- Task selesai (PR ter-merge squash di `main`, origin/main `cc0abf5`+):
  - T1.1 commit awal di main `docs: commit awal proyek Sistem Pengaduan Mahasiswa` (README, .gitignore, .nvmrc, docs/PRD.md, AGENTS.md dari Lampiran D, docs/PROGRESS.md, docs/BUTUH-MANUSIA.md; + package.json minimal agar `npm run lint`/`npm test` bisa dijalankan). Satu-satunya push langsung ke main.
  - T1.2 PR #6 `docs/issue-pr-template` `docs: tambah template Issue dan PR` (bug_report Lampiran A, feature_request, risk, PR Lampiran B).
  - T1.3 PR #5 `docs/issues-backlog` `docs: daftar backlog Issue, label, dan milestone` + **dibuat di GitHub** (lewat GitHub API karena `gh` tidak terpasang; diverifikasi): label `feature`/`bug`/`risk`/`docs`; milestone **M1–M6**; **32 Issue** (FR-01…FR-12 + output Bagian 13 + risiko bernilai ≥3); fallback `docs/issues-backlog.md`.
  - T1.4 PR #2 `docs/desain` `docs: tambah desain halaman, ERD, dan diagram status` (docs/desain.md).
  - T1.5 PR #1 `docs/risk-register-v1` `docs: risk register v1 R-01 sampai R-14` (docs/risk-management.md v1).
  - T1.6 PR #3 `docs/butuh-manusia` `docs: instruksi branch protection untuk manusia`.
  - PROGRESS PR #4 `docs/progress-fase-1`, lalu `docs/progress-fase-1-final`. Approval manusia dilakukan pemilik repo.
- Exit criteria:
  - [x] Issue dan milestone ada (T1.3; 32 Issue + M1–M6 + label; diverifikasi via API; fallback docs/issues-backlog.md)
  - [x] Desain ter-merge lewat PR (T1.4; PR #2)
  - [x] Risk register v1 ter-merge lewat PR (T1.5; PR #1)
  - [x] Branch protection aktif (T1.6; PRD hanya-manusia + Bagian 9 `gh`; diaktifkan + diverifikasi: wajib PR + 1 approval + dismiss stale + no force-push + no delete + squash-only `allow_squash_merge` + hapus branch otomatis + secret scanning + push protection + Dependabot alerts; `enforce_admins`=false; **tidak** wajibkan check `ci` sampai T2.1/Fase 4 T4.4 karena CI belum ada; satu-satunya commit langsung `main` T1.1).
- Keputusan dan catatan:
  - Stack PRD default Node.js 20 + Express + SQLite; `.nvmrc`=20. Lokal terdeteksi Node v24; rekomendasi pakai Node 20 (nvm). Terkait R-10. Struktur repo PRD Bagian 6. (User menanyakan "PHP Rust"; dipilih PRD default Node.js.)
  - `gh` tidak terpasang; T1.3 dikerjakan lewat GitHub API dengan token git (tidak dicetak/di-commit); approval PR manusia; fallback docs/issues-backlog.md.
  - Commit awal di main (T1.1) satu-satunya push langsung ke main; selanjutnya satu task = satu branch = satu PR; merge squash. Task Fase 1 branch dari main; manusia merge berurutan.
  - npm run lint + npm test dijalankan sebelum setiap commit (Fase 1 belum ada kode; `node --test` 0 test; lint no-op honest; ESLint penuh T2.1). `npm test` jalan di Node v24 lokal; CI pakai Node 20.
  - Risk review per PRD Bagian 8 (akhir Fase 1): register v1 lengkap R-01…R-14; status semua Terbuka; pemilik TBD; skor residual estimasi belum diverifikasi (ditetapkan ulang T3.5/T6.1); matriks 3×3 + rencana cadangan 3 risiko tertinggi draft.
- Risiko baru:
  - R-15 (Operasional, K2 D2=4, skor 4): agent `gh` absent; token scope tidak pasti; branch protection + human-only → bergantung manusia; mitigasi docs/BUTUH-MANUSIA.md + API fallback + tidak memalsukan.
  - R-16 (Proyek, K2 D2=4, skor 4): konflik merge paralel docs; mitigasi merge berurutan + PR kecil + review. Terkait R-04. (Sudah terjadi: progress-fase-1 di-merge lebih dulu; diselesaikan docs/progress-fase-1-final.)
- Butuh manusia: lihat docs/BUTUH-MANUSIA.md

## Fase 2: Implementasi (rilis v0.1.0)
- Status: belum mulai

## Fase 3: Pengujian dan Analisis Bug (rilis v0.2.0)
- Status: belum mulai

## Fase 4: CI/CD GitHub
- Status: belum mulai

## Fase 5: Deployment (rilis v1.0.0)
- Status: belum mulai

## Fase 6: Evaluasi dan Laporan
- Status: belum mulai
