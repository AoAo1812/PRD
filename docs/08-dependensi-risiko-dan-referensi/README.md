# Bagian 8 — Dependensi, Risiko, dan Referensi

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 7 — Acceptance Criteria, Pengujian, dan Definition of Done](../07-ac-pengujian-dan-dod/README.md)

## 20. Dependensi dan Asumsi

### Dependensi

- Database relasional untuk data akun, laporan, status, tindak lanjut, foto, dan notifikasi.
- Penyimpanan berkas untuk foto bukti.
- Layanan email hanya jika reset password harus mengirim token melalui email.
- Mekanisme sesi dan konfigurasi HTTPS untuk deployment produksi.

### Asumsi

- Satu akun mahasiswa diidentifikasi secara unik dengan email dan NIM.
- Satu laporan memiliki satu kategori dan dapat memiliki nol sampai empat foto.
- Admin adalah satu-satunya peran yang mencatat penanganan dan hasil yang ditampilkan kepada pelapor.
- Isi foto dan laporan tidak dipublikasikan untuk pengguna umum.
- Status dapat diperbarui Admin dengan menjaga seluruh jejak perubahan.

## 21. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Foto berukuran besar atau berbahaya | Penyimpanan penuh atau berkas tidak aman | Batasi ukuran/jumlah, validasi isi, gunakan nama acak, dan batasi akses. |
| Perubahan status tanpa alasan/hasil | Pelapor tidak memahami keputusan atau hasil | Wajibkan alasan penolakan dan hasil sebelum status disimpan. |
| Mahasiswa mengakses laporan lain | Kebocoran data pribadi | Terapkan pemeriksaan role dan pemilik pada setiap operasi server. |
| Admin menjadi titik tunggal pencatatan | Tindak lanjut dapat tertunda saat Admin tidak tersedia | Tetapkan pemilik operasional dan prosedur penggantian Admin di tingkat kampus. |
| Email reset belum dikonfigurasi | Pengguna tidak dapat memulihkan akun secara mandiri | Tentukan penyedia email dan alur reset sebelum produksi. |
| Kebijakan transisi status belum lengkap | Status laporan berubah secara tidak konsisten | Putuskan transisi yang diizinkan dan kebijakan membuka kembali sebelum implementasi final. |

## 22. Keputusan dan Pertanyaan Terbuka

### Keputusan yang Sudah Ditetapkan

- Hanya ada dua role: mahasiswa dan Admin.
- Admin mencatat semua verifikasi, penolakan, tindak lanjut, dan hasil penanganan.
- Laporan baru berstatus Menunggu Verifikasi.
- Penolakan memerlukan alasan; penyelesaian memerlukan hasil penanganan.

### Pertanyaan yang Perlu Dijawab

1. Apakah NIM wajib untuk semua mahasiswa dan apakah formatnya dibatasi oleh institusi?
2. Apakah email harus diverifikasi sebelum mahasiswa dapat mengirim laporan?
3. Apa rentang status dan transisi yang diizinkan, termasuk kemungkinan membuka kembali laporan Selesai?
4. Apakah laporan Ditolak dapat diedit/dikirim ulang atau mahasiswa harus membuat laporan baru?
5. Berapa lama foto, akun, pesan kontak, dan riwayat laporan disimpan?
6. Apakah rekap diunduh sebagai CSV, PDF, atau keduanya?
7. Siapa pemilik produk, Admin operasional, dan penanggung jawab layanan email?
8. Stack final yang dipilih: Next.js/TypeScript dengan Prisma dan PostgreSQL/SQLite, atau alternatif yang disetujui?

## 23. Referensi

- **PRD-SICEPU** — sumber kebutuhan produk, peran, halaman, skema entitas, dan alur pelaporan kerusakan fasilitas kampus.
- **PRD-001 Billing Account Ledger Camaba** — acuan gaya dokumen ringkas: informasi dokumen, ringkasan, masalah, tujuan terukur, scope, pengguna, kebutuhan, aturan, acceptance criteria, Definition of Done, risiko, dan pertanyaan terbuka.
- **PRD-002 Feature-Dependent Integration Gating** — acuan kedalaman spesifikasi: kebutuhan ber-ID, proses, arsitektur/data, keamanan, kasus tidak normal, pengujian, acceptance criteria, dan rollout.
