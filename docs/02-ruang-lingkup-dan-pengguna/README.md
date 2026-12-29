# Bagian 2 — Ruang Lingkup dan Pengguna

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 1 — Pendahuluan](../01-pendahuluan/README.md) · Berikutnya: [Bagian 3 — Kebutuhan Fungsional](../03-kebutuhan-fungsional/README.md)

## 5. Ruang Lingkup

### 5.1 Termasuk

- Landing page SICEPU, informasi fitur, FAQ, statistik, alur penggunaan, dan formulir kontak.
- Pendaftaran mahasiswa, login berdasarkan peran, pemulihan password, logout, dan pengelolaan profil.
- Dashboard mahasiswa, pengiriman laporan, foto bukti, pencarian dan filter riwayat, detail, serta notifikasi.
- Login dan dashboard Admin.
- Verifikasi atau penolakan laporan, pencatatan tindak lanjut, perubahan status, hasil penanganan, dan notifikasi.
- CRUD kategori fasilitas, daftar mahasiswa, arsip riwayat laporan, dan rekapitulasi.
- Validasi sisi server, pembatasan tipe dan ukuran foto, proteksi halaman/aksi berbasis peran, dan pesan kesalahan yang dapat dipahami.

### 5.2 Tidak Termasuk pada Rilis Ini

- Akun atau dashboard petugas penanganan yang terpisah dari Admin.
- Aplikasi native Android/iOS.
- Penugasan otomatis kepada unit atau teknisi.
- Integrasi email/SMS/push pihak ketiga, kecuali kemudian disetujui sebagai kebutuhan tersendiri.
- Penentuan SLA atau tenggat penyelesaian yang mengikat.

## 6. Pengguna dan Hak Akses

| Peran | Tujuan | Hak utama |
| --- | --- | --- |
| Mahasiswa | Melaporkan kerusakan dan mengikuti perkembangannya. | Mengelola profil sendiri, mengirim laporan, melihat hanya laporan milik sendiri, membaca notifikasi sendiri, dan mengubah password. |
| Admin | Mengelola laporan dan data pendukung SICEPU. | Melihat seluruh laporan, mengubah status, mencatat tindak lanjut, mengelola kategori, melihat daftar mahasiswa, mengakses rekap, dan mengelola profil Admin. |

Tidak ada peran Petugas. Semua perubahan status, catatan tindak lanjut, alasan penolakan, dan hasil penanganan yang terlihat pelapor dicatat dengan identitas Admin yang melakukan perubahan.

## 7. User Story

- **US-01** Sebagai mahasiswa, saya ingin membuat akun agar dapat melaporkan kerusakan atas nama saya.
- **US-02** Sebagai mahasiswa, saya ingin menyertakan kategori, lokasi, deskripsi, dan foto agar Admin memahami kerusakan.
- **US-03** Sebagai mahasiswa, saya ingin mencari laporan dan melihat detailnya agar dapat mengetahui status dan tindak lanjut.
- **US-04** Sebagai mahasiswa, saya ingin menerima notifikasi ketika laporan berubah agar tidak perlu memeriksa sistem berulang kali.
- **US-05** Sebagai Admin, saya ingin memverifikasi atau menolak laporan dengan alasan agar keputusan dapat dipahami dan ditelusuri.
- **US-06** Sebagai Admin, saya ingin mencatat koordinasi dan perkembangan agar pelapor memperoleh informasi yang akurat.
- **US-07** Sebagai Admin, saya ingin mencatat hasil sebelum menandai laporan selesai agar hasil penanganan tidak kosong.
- **US-08** Sebagai Admin, saya ingin mengelola kategori, melihat data mahasiswa, dan memfilter rekap agar informasi laporan dapat dikelola dan ditinjau.
