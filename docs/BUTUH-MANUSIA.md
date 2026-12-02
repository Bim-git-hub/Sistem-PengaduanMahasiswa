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

Aktifkan manusia di GitHub (T1.6; PRD Bagian 9 "Pengaturan repository", Bagian 12 exit Fase 1). Agent tidak punya izin admin repo. Langkah persis:

1. Buka repo → **Settings** → **Branches** → **Add branch protection rule** (atau **Rules → Rulesets**).
2. Branch name pattern: `main`.
3. Centang **Require a pull request before merging**.
   - **Require approvals**: minimal **1**.
   - Centang **Dismiss stale pull request approvals when new commits are pushed** (approval lama dibuang bila ada commit baru).
4. Centang **Require status checks to pass before merging**.
   - Tambahkan required status check **`ci`** (nama job di `.github/workflows/ci.yml`, dipasang Fase 2; sampai ada job `ci`, check ini baru bisa dipilih setelah CI pertama jalan).
   - (Opsional) **Require branches to be up to date before merging.**
5. Centang **Do not allow force pushes** (tanpa force-push).
6. Centang **Do not allow deletions** (tanpa penghapusan branch `main`).
7. Pilih **Squash** sebagai satu-satunya mode merge: Settings → General → Pull Requests → centang **Allow squash merging**, matikan **Allow merge commits** dan **Allow rebase merging**; centang **Automatically delete head branches**.
8. **Settings** → **Code security and analysis** → aktifkan **Secret scanning** dan **Dependabot alerts** (dan push protection bila tersedia).
9. Secrets (Fase 4/5, nanti): `RENDER_DEPLOY_HOOK_URL`; variable `APP_URL`. Jangan commit secret; pakai `.env.example`.

Catatan: satu-satunya commit langsung ke `main` adalah commit awal T1.1; setelah itu semua perubahan lewat PR + approval + check `ci` hijau. Sampai branch protection aktif, agent tetap memakai branch + PR dan tidak push langsung ke `main`.
