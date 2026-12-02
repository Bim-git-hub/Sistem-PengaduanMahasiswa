# Progress

## Fase 1: Perencanaan dan Desain
- Status: berjalan (task T1.1–T1.6 selesai; exit criteria menunggu aksi manusia: PR merge + branch protection + Issue/milestone; belum ditandai selesai)
- Task selesai:
  - T1.1 commit awal di main `docs: commit awal proyek Sistem Pengaduan Mahasiswa` (README, .gitignore, .nvmrc, docs/PRD.md, AGENTS.md dari Lampiran D, docs/PROGRESS.md, docs/BUTUH-MANUSIA.md; + package.json minimal agar `npm run lint`/`npm test` bisa dijalankan). Push origin main OK.
  - T1.2 branch `docs/issue-pr-template`, `docs: tambah template Issue dan PR` (bug_report Lampiran A, feature_request, risk, PR Lampiran B).
  - T1.3 branch `docs/issues-backlog`, `docs: daftar backlog Issue, label, dan milestone` (docs/issues-backlog.md; `gh` tidak terpasang).
  - T1.4 branch `docs/desain`, `docs: tambah desain halaman, ERD, dan diagram status` (docs/desain.md).
  - T1.5 branch `docs/risk-register-v1`, `docs: risk register v1 R-01 sampai R-14` (docs/risk-management.md v1).
  - T1.6 branch `docs/butuh-manusia`, `docs: instruksi branch protection untuk manusia`.
  - PR belum dibuat: `gh` tidak terpasang + approval manusia wajib. Branch di-push; manusia buka PR dari tautan output push + approve. Nomor PR belum diketahui (tidak diarang).
- Exit criteria:
  - [ ] Issue dan milestone ada (T1.3; fallback docs/issues-backlog.md dibuat; manusia buat di GitHub atau pasang `gh`)
  - [ ] Desain ter-merge lewat PR (T1.4; branch `docs/desain` siap, menunggu review + approve + merge squash)
  - [ ] Risk register v1 ter-merge lewat PR (T1.5; branch `docs/risk-register-v1` siap, menunggu review + approve + merge squash)
  - [ ] Branch protection aktif (T1.6; instruksi persis di docs/BUTUH-MANUSIA.md; hanya manusia; sampai aktif, agent tetap tidak push langsung ke main)
- Keputusan dan catatan:
  - Stack PRD default Node.js 20 + Express + SQLite; `.nvmrc`=20. Lokal terdeteksi Node v24; rekomendasi pakai Node 20 (nvm). Terkait R-10. Struktur repo PRD Bagian 6. (User menanyakan "PHP Rust"; dipilih PRD default Node.js.)
  - `gh` tidak terpasang; T1.3 fallback docs/issues-backlog.md; PR/Issue/approve manusia.
  - Commit awal di main (T1.1) satu-satunya push langsung ke main; selanjutnya satu task = satu branch = satu PR. Task Fase 1 independen → branch dari main; manusia merge berurutan (T1.2, T1.3, T1.4, T1.5, T1.6, lalu docs/progress-fase-1).
  - npm run lint + npm test dijalankan sebelum setiap commit (Fase 1 belum ada kode; `node --test` 0 test; lint no-op honest; ESLint penuh T2.1). `npm test` jalan di Node v24 lokal; CI akan pakai Node 20.
  - Risk review per PRD Bagian 8 (akhir Fase 1): register v1 lengkap R-01…R-14; status semua Terbuka; pemilik TBD; skor residual estimasi belum diverifikasi (ditetapkan ulang T3.5/T6.1); matriks 3×3 + rencana cadangan 3 risiko tertinggi draft.
- Risiko baru:
  - R-15 (Operasional, K2 D2=4, score 4, sementara di sini; akan dimasukkan ke register saat PR merge): Agent tidak punya `gh`/izin admin → PR, Issue, milestone, branch protection bergantung manusia; mitigasi docs/BUTUH-MANUSIA.md + docs/issues-backlog.md. (Tidak memalsukan PR/Issue.)
  - R-16 (Proyek, K2 D2=4, score 4, sementara di sini): Branch per task belum ter-merge → pekerjaan paralel bisa konflik (terutama docs/BUTUH-MANUSIA.md, docs/PROGRESS.md, docs/risk-management.md); mitigasi merge berurutan + review manusia + PR kecil. Terkait R-04.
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
