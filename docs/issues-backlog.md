# Backlog Issue (T1.3)

`gh` tidak terpasang di environment agent, jadi backlog ini ditulis manual (PRD Bagian 12 T1.3 fallback). Buat Issue + milestone + label di GitHub dari daftar di bawah; bila `gh` tersedia, jalankan perintah yang dicontohkan.

## Label

- `feature`
- `bug`
- `risk`
- `docs`

## Milestone

| Milestone | Fase | PRD |
| --- | --- | --- |
| M1 | Perencanaan dan Desain | Bagian 12 Fase 1 |
| M2 | Implementasi (rilis v0.1.0) | Bagian 12 Fase 2 |
| M3 | Pengujian dan Analisis Bug (rilis v0.2.0) | Bagian 12 Fase 3 |
| M4 | CI/CD GitHub | Bagian 12 Fase 4 |
| M5 | Deployment (rilis v1.0.0) | Bagian 12 Fase 5 |
| M6 | Evaluasi dan Laporan | Bagian 12 Fase 6 |

Contoh `gh`:

```bash
gh label create feature && gh label create bug && gh label create risk && gh label create docs
gh api repos/:owner/:repo/milestones -f title="M1" -f description="Perencanaan dan Desain"
```

## Issue kebutuhan fungsional (label `feature`, milestone M2)

Kategori pengaduan: Akademik, Fasilitas, Administrasi, Keuangan, Layanan Kampus, Lainnya. Status: Baru, Diproses, Selesai, Ditolak. Minimal satu test otomatis per FR.

| ID | Judul Issue | Acceptance criteria |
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

## Issue dokumen output (label `docs`)

Milestone sesuai fase. Tiap Issue menunjuk kriteria penerimaan PRD Bagian 13.

| Output UAS | Lokasi | Milestone |
| --- | --- | --- |
| Aplikasi sederhana yang dapat dijalankan | Root repo; URL publik | M2/M5 |
| Repository GitHub dengan riwayat commit, branch, dan workflow CI/CD | Repo GitHub | M2/M4 |
| Dokumen manajemen risiko | docs/risk-management.md | M1 (review tiap fase) |
| Laporan analisis dan perbaikan bug | docs/bug-analysis.md | M3 |
| Dokumentasi penerapan DevOps | docs/devops.md dan docs/ci-cd.md | M4/M5 |
| Presentasi dan demonstrasi aplikasi | docs/presentasi.md, docs/demo-script.md | M6 |
| Laporan akhir | docs/laporan.md | M6 |
| Desain | docs/desain.md | M1 |
| Bukti | docs/evidence/ | M1+ |
| Keputusan manusia | docs/BUTUH-MANUSIA.md | M1+ |

## Issue risiko (label `risk`)

Risiko bernilai 3 ke atas punya Issue berlabel `risk`, terkait ID di docs/risk-management.md: R-01, R-02, R-03, R-05, R-06, R-07, R-08, R-09, R-12, R-13, R-14. Agent menambahkan minimal dua risiko baru (PRD Bagian 8).

## Catatan

- Satu task = satu Issue = satu branch `feature/<nomor>-<slug>`, `fix/<nomor>-<slug>`, atau `docs/<slug>` = satu PR dengan `Closes #<nomor>`.
- Task Fase 1 yang sudah dikerjakan agent: T1.1, T1.2, T1.3, T1.4, T1.5, T1.6 (lihat docs/PROGRESS.md).
