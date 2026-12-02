# Butuh Manusia

Hal yang tidak bisa dikerjakan agent (akun, kredensial, token, secret, keputusan kelompok). Agent menulis langkah persisnya di sini lalu melanjutkan task lain yang tidak terblokir (PRD Bagian 2, aturan 7).

## Fase 1

- [ ] Buat repo GitHub kosong, undang semua anggota sebagai collaborator, simpan kredensial push untuk agent. (Repo `https://github.com/Bim-git-hub/Sistem-PengaduanMahasiswa.git` sudah ada; verifikasi akses push.)
- [ ] Pasang GitHub CLI `gh` + login (`gh auth login`) agar agent bisa membuat Issue, milestone, label, dan PR otomatis. Bila tidak, buat manual dari docs/issues-backlog.md.
- [ ] Buat Issue + milestone + label dari docs/issues-backlog.md (T1.3), bila `gh` tidak tersedia.
- [ ] Review dan approve setiap PR; merge squash ke `main`. Agent tidak meng-approve PR sendiri.
- [ ] Isi kolom `Pemilik` (nama anggota) di docs/risk-management.md.
- [ ] Aktifkan branch protection + secret scanning (instruksi di bagian "Branch protection" di bawah; T1.6).
- [ ] Siapkan Node.js 20 di mesin agent (`.nvmrc`=20; rekomendasi `nvm install 20`); environment terdeteksi Node v24.

## Branch protection

(Diisi T1.6.)
