# PRD SICEPU

## Sistem Informasi Pelaporan Kerusakan Fasilitas Kampus

> Indeks: [Daftar Isi](../README.md) · Berikutnya: [Bagian 2 — Ruang Lingkup dan Pengguna](../02-ruang-lingkup-dan-pengguna/README.md)

Dokumen ini menetapkan kebutuhan produk SICEPU untuk pelaporan dan pengelolaan kerusakan fasilitas kampus. Mahasiswa mengirim serta memantau laporan; Admin memverifikasi dan mencatat seluruh tindak lanjut sampai laporan selesai atau ditolak. Tidak ada peran petugas penanganan yang terpisah.

## 1. Informasi Dokumen

| Item | Isi |
| --- | --- |
| ID | PRD-SICEPU |
| Versi | 0.2.0 |
| Status | Draf untuk ditinjau |
| Tanggal | 2026-12-12 |
| Pemilik produk | Belum ditentukan |
| Pengguna utama | Mahasiswa dan Admin |
| Produk | Sistem Informasi Pelaporan Kerusakan Fasilitas Kampus |
| Dokumen sumber | PRD SICEPU; PRD-001 Billing Account Ledger Camaba; PRD-002 Feature-Dependent Integration Gating |

### 1.1 Riwayat Revisi

| Versi | Tanggal | Perubahan |
| --- | --- | --- |
| 0.1.0 | Sebelumnya | Kebutuhan awal SICEPU: halaman mahasiswa, admin, laporan, kategori, status, dan notifikasi. |
| 0.2.0 | 2026-12-12 | Disusun ulang dengan informasi dokumen, tujuan terukur, scope, kebutuhan ber-ID, aturan bisnis, alur, skema data, acceptance criteria, Definition of Done, dan pertanyaan terbuka. Ruang lingkup dan dua peran utama dipertahankan. |

## 2. Ringkasan

SICEPU menyediakan satu alur terpusat untuk melaporkan kerusakan fasilitas kampus dan mengikuti penanganannya. Mahasiswa membuat akun, mengirim laporan beserta foto, lalu melihat status, riwayat, dan catatan Admin. Admin mengelola kategori, memverifikasi laporan, mencatat tindak lanjut, memperbarui status, dan memasukkan alasan penolakan atau hasil penanganan.

Setiap laporan memiliki identitas, pelapor, kategori, lokasi, status terkini, riwayat perubahan, dan catatan penanganan. Perubahan status yang dilakukan Admin tercatat dan memicu notifikasi kepada mahasiswa yang membuat laporan.

## 3. Latar Belakang dan Masalah

Pelaporan kerusakan yang disampaikan secara terpisah menyulitkan mahasiswa mengetahui apakah laporan sudah diterima dan menyulitkan kampus menelusuri tindak lanjutnya. Informasi lokasi, bukti foto, kategori, keputusan, dan hasil penanganan dapat tersebar di banyak kanal.

SICEPU menyatukan data tersebut dalam satu sistem. Mahasiswa dapat melihat perkembangan laporan miliknya. Admin memiliki satu ruang kerja untuk meninjau laporan dan mencatat hasil penanganan. Sistem tidak menetapkan akun petugas terpisah; koordinasi yang dicatat untuk pelapor dilakukan oleh Admin.

## 4. Tujuan dan Ukuran Keberhasilan

| ID | Tujuan | Ukuran keberhasilan |
| --- | --- | --- |
| G-01 | Laporan dapat dikirim dengan informasi yang cukup untuk ditinjau. | Laporan menyimpan judul, kategori, lokasi, deskripsi, pelapor, waktu, dan foto opsional. |
| G-02 | Mahasiswa dapat memantau laporan miliknya. | Daftar dan detail laporan menampilkan status terbaru, riwayat, serta catatan yang tersedia. |
| G-03 | Admin dapat mengelola siklus laporan secara tertelusur. | Verifikasi, penolakan, tindak lanjut, dan penyelesaian tercatat beserta waktu dan Admin pelaksana. |
| G-04 | Perubahan yang relevan sampai kepada pelapor. | Perubahan status dan tindak lanjut menghasilkan notifikasi untuk mahasiswa pemilik laporan. |
| G-05 | Admin dapat memahami beban laporan. | Dashboard dan rekap menampilkan total laporan menurut status, kategori, dan periode yang dipilih. |
