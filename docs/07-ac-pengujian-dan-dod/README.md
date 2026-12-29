# Bagian 7 — Acceptance Criteria, Pengujian, dan Definition of Done

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 6 — Non-Fungsional dan Notifikasi](../06-nonfungsional-dan-notifikasi/README.md) · Berikutnya: [Bagian 8 — Dependensi, Risiko, dan Referensi](../08-dependensi-risiko-dan-referensi/README.md)

## 17. Acceptance Criteria

| ID | Kriteria penerimaan |
| --- | --- |
| AC-01 | Pengunjung dapat membaca landing page, membuka FAQ, dan mengirim form kontak yang valid. |
| AC-02 | Mahasiswa dapat mendaftar dan login; data tidak valid atau duplikat ditolak dengan pesan yang jelas. |
| AC-03 | Mahasiswa dapat mengirim laporan dengan foto valid; laporan tersimpan dengan status awal Menunggu Verifikasi dan terlihat di riwayatnya. |
| AC-04 | Mahasiswa tidak dapat melihat atau mengubah laporan milik mahasiswa lain, termasuk melalui URL atau permintaan API langsung. |
| AC-05 | Detail laporan menampilkan foto, status terkini, seluruh riwayat, catatan Admin, alasan penolakan, atau hasil penyelesaian sesuai keadaan laporan. |
| AC-06 | Admin dapat memverifikasi laporan dan perubahan tersebut muncul di riwayat serta notifikasi mahasiswa. |
| AC-07 | Sistem menolak penolakan tanpa alasan dan menolak status Selesai tanpa hasil penanganan. |
| AC-08 | Admin dapat menambah tindak lanjut; catatan tersimpan dengan Admin dan waktu serta memicu notifikasi mahasiswa. |
| AC-09 | Perubahan status yang sah tercatat tanpa menghapus riwayat sebelumnya. |
| AC-10 | CRUD kategori berjalan; kategori yang masih digunakan tidak dapat dihapus. |
| AC-11 | Pencarian, filter, pagination, rekap status/kategori/periode, dan ekspor menghasilkan data sesuai filter. |
| AC-12 | Reset password menolak token kedaluwarsa dan token yang sudah dipakai. |
| AC-13 | Akses tanpa sesi atau dengan role yang salah ditolak di sisi server. |
| AC-14 | Tampilan dan umpan balik dapat digunakan pada ukuran layar ponsel dan desktop. |

## 18. Strategi Pengujian

- **Unit:** validasi akun/laporan, aturan transisi status, kewajiban alasan/hasil, batas unggahan, token reset, dan perhitungan statistik.
- **Integrasi:** pembuatan laporan, relasi foto, notifikasi Admin, tindak lanjut Admin, riwayat perubahan, notifikasi mahasiswa, CRUD kategori, dan ekspor rekap.
- **Otorisasi:** uji mahasiswa mengakses data/aksi Admin, mahasiswa membuka laporan lain, akses tanpa sesi, dan Admin pada operasi mahasiswa.
- **Alur ujung ke ujung:** daftar → login → kirim laporan → verifikasi → tindak lanjut → Dalam Proses → Selesai → mahasiswa melihat hasil dan notifikasi; alur penolakan wajib mencakup alasan.
- **Antarmuka:** uji formulir invalid, loading/sukses/gagal, foto, pagination, filter, responsivitas, dan navigasi keyboard dasar.
- **Keamanan:** uji XSS pada teks yang disimpan, file yang tidak valid, batas ukuran, percobaan token ulang, dan akses foto.

## 19. Definition of Done

- [ ] Semua FR, BR, NFR, dan AC yang disepakati telah dipetakan ke implementasi.
- [ ] Role dan kepemilikan data diuji di sisi server.
- [ ] Perubahan status, tindak lanjut, dan notifikasi tersimpan konsisten serta dapat ditelusuri.
- [ ] Validasi lampiran dan validasi sisi server diterapkan.
- [ ] Semua halaman utama telah ditinjau di desktop dan ponsel.
- [ ] Seed mencakup akun Admin, akun mahasiswa, kategori, serta laporan contoh untuk kelima status.
- [ ] `.env.example`, dokumentasi setup, migrasi/skema, dan instruksi seed tersedia.
- [ ] Strategi backup, konfigurasi sesi produksi, HTTPS, dan pemulihan reset password disepakati sebelum rilis.
