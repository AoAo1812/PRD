# Pemetaan Fitur dari Kebutuhan Fungsional

Dokumen ini memetakan 29 kebutuhan fungsional (FR-001 s.d. FR-029) pada [Bagian 3 — Kebutuhan Fungsional](./README.md) menjadi fitur-fitur yang berdiri sendiri.

**Definisi fitur:** satu kapabilitas, halaman, atau alur pengguna yang dapat didemonstrasikan secara mandiri. Beberapa FR yang mendeskripsikan bagian dari halaman atau alur yang sama digabung menjadi satu fitur.

**Hasil:** 29 FR menjadi **23 fitur**.

| No | Fitur | FR |
| --- | --- | --- |
| 1 | Landing Page (hero, fitur, statistik, alur, testimoni, FAQ, footer) | FR-001, FR-002, FR-003 |
| 2 | Formulir Kontak | FR-004 |
| 3 | Registrasi Mahasiswa | FR-005 |
| 4 | Login Mahasiswa (termasuk Remember Me) | FR-006 |
| 5 | Login Admin | FR-007 |
| 6 | Lupa & Reset Password | FR-008 |
| 7 | Logout | FR-009 |
| 8 | Profil & Ubah Password (Mahasiswa/Admin) | FR-010, FR-029 |
| 9 | Dashboard Mahasiswa | FR-011 |
| 10 | Buat Laporan Kerusakan (form, validasi foto, pratinjau, submit) | FR-012, FR-013, FR-014 |
| 11 | Riwayat Laporan Mahasiswa | FR-015 |
| 12 | Detail Laporan | FR-016 |
| 13 | Notifikasi Mahasiswa | FR-017 |
| 14 | Dashboard Admin | FR-018 |
| 15 | Data Laporan Admin | FR-019 |
| 16 | Verifikasi / Tolak Laporan | FR-020 |
| 17 | Catatan Tindak Lanjut | FR-021 |
| 18 | Ubah Status & Hasil Penanganan | FR-022, FR-023 |
| 19 | Manajemen Kategori Fasilitas | FR-024 |
| 20 | Data Mahasiswa Admin | FR-025 |
| 21 | Riwayat Laporan Admin | FR-026 |
| 22 | Rekapitulasi Laporan | FR-027 |
| 23 | Notifikasi Admin | FR-028 |

## Catatan Penggabungan

- **FR-001–FR-003** merupakan bagian-bagian dari satu halaman Landing Page.
- **FR-012–FR-014** merupakan satu alur pengiriman laporan: form, validasi/pratinjau foto, lalu hasil submit.
- **FR-022–FR-023** merupakan satu alur pengelolaan status oleh Admin; FR-023 adalah aturan khusus untuk status Selesai.
- **FR-029** sebagian duplikat dengan **FR-010** (profil dan ubah password sudah mencakup Admin) dan **FR-009** (logout).
- **Login Mahasiswa (FR-006)** dan **Login Admin (FR-007)** dihitung sebagai dua fitur karena FR-007 menyebut halaman login Admin dengan pembatasan peran. Jika keduanya digabung menjadi satu fitur login multi-peran, totalnya menjadi **22 fitur**.

## Ringkasan

| Level | Jumlah |
| --- | --- |
| Kebutuhan fungsional (FR) | 29 |
| Fitur | 23 |
| Fitur jika login Mahasiswa dan Admin digabung | 22 |
