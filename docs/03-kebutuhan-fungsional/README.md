# Bagian 3 — Kebutuhan Fungsional

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 2 — Ruang Lingkup dan Pengguna](../02-ruang-lingkup-dan-pengguna/README.md) · Berikutnya: [Bagian 4 — Aturan Bisnis dan Alur](../04-aturan-bisnis-dan-alur/README.md)

> Lihat juga: [Pemetaan Fitur dari Kebutuhan Fungsional](./pemetaan-fitur.md) — 29 FR menjadi 23 fitur.

## 8. Kebutuhan Fungsional

### 8.1 Informasi Publik dan Kontak

| ID | Kebutuhan |
| --- | --- |
| FR-001 | Sistem menampilkan nama dan identitas SICEPU, Home, Features, FAQ, Contact, serta tombol Login dan Register. |
| FR-002 | Landing page menjelaskan fitur pelaporan, pemantauan, analitik, keamanan, unggah foto, dan akses perangkat mobile. |
| FR-003 | Landing page menampilkan statistik, alur penggunaan, testimoni, FAQ, dan footer. Nilai statistik bersumber dari data sistem. |
| FR-004 | Form kontak menerima nama, email, subjek, pesan, dan waktu pengiriman, lalu menyimpan pesan ke `pesan_kontak`. |

### 8.2 Autentikasi dan Profil

| ID | Kebutuhan |
| --- | --- |
| FR-005 | Mahasiswa dapat mendaftar dengan nama, NIM, email, email cadangan, password, dan konfirmasi password. Sistem memvalidasi kelengkapan, format, keunikan email/NIM, dan kesesuaian password. |
| FR-006 | Mahasiswa dapat login menggunakan email dan password. Opsi Remember Me memperpanjang masa sesi sesuai kebijakan sesi yang ditetapkan. |
| FR-007 | Admin dapat login dengan email dan password. Sistem menolak akun yang bukan berperan Admin pada halaman login Admin. |
| FR-008 | Sistem menyediakan Forgot Password dan reset password melalui token terbatas masa berlaku. Token hanya dapat digunakan satu kali. Pengiriman token melalui email memerlukan konfigurasi layanan email. |
| FR-009 | Pengguna dapat logout dengan konfirmasi. Sesi dihapus setelah logout. |
| FR-010 | Mahasiswa dan Admin dapat melihat serta mengubah data profil yang diizinkan, dan mengubah password setelah memverifikasi password saat ini. |

### 8.3 Fitur Mahasiswa

| ID | Kebutuhan |
| --- | --- |
| FR-011 | Dashboard mahasiswa menampilkan nama pengguna, jumlah seluruh laporan, jumlah Menunggu Verifikasi, Dalam Proses, dan Selesai, laporan terbaru, serta akses Buat Laporan. |
| FR-012 | Form laporan menerima judul, kategori fasilitas, lokasi, deskripsi, dan maksimal empat foto bukti opsional. Kategori berasal dari data kategori aktif. |
| FR-013 | Sistem memvalidasi foto berdasarkan tipe JPG, PNG, atau WEBP dan ukuran maksimal 5 MB per foto. Sistem menampilkan pratinjau sebelum pengiriman. |
| FR-014 | Laporan yang berhasil dikirim memperoleh nomor laporan, waktu pengiriman, status awal Menunggu Verifikasi, satu catatan awal pada riwayat status, dan notifikasi untuk Admin. |
| FR-015 | Riwayat mahasiswa hanya menampilkan laporan milik akun tersebut dan menyediakan pencarian, filter status, kategori, serta akses Detail. |
| FR-016 | Detail laporan menampilkan seluruh data laporan, foto, status terkini, riwayat status, catatan tindak lanjut, alasan penolakan jika ada, dan hasil penanganan jika selesai. |
| FR-017 | Halaman Notifikasi menampilkan judul/nomor laporan, pesan, waktu, status dibaca, dan tautan ke detail. Mahasiswa dapat menandai notifikasi sebagai dibaca. |

### 8.4 Fitur Admin

| ID | Kebutuhan |
| --- | --- |
| FR-018 | Dashboard Admin menampilkan seluruh laporan dan jumlah menurut Menunggu Verifikasi, Diverifikasi, Dalam Proses, Selesai, dan Ditolak, serta daftar laporan terbaru. |
| FR-019 | Data Laporan menyediakan pencarian, filter status dan kategori, tabel hasil, detail, serta pagination. |
| FR-020 | Untuk laporan Menunggu Verifikasi, Admin dapat memverifikasi menjadi Diverifikasi atau menolak dengan alasan yang wajib diisi. |
| FR-021 | Admin dapat menambahkan catatan tindak lanjut dan tanggal pencatatannya. Catatan ditampilkan pada detail laporan dan menghasilkan notifikasi kepada mahasiswa. |
| FR-022 | Admin dapat memperbarui status laporan. Setiap perubahan mencatat Admin, status, keterangan, dan waktu pada `riwayat_status`, kemudian mengirim notifikasi kepada mahasiswa. |
| FR-023 | Status Selesai hanya dapat disimpan jika hasil penanganan telah diisi. Hasil ditampilkan kepada mahasiswa. |
| FR-024 | Admin dapat mengelola kategori dengan menambah, mengubah, dan menghapus. Sistem mencegah penghapusan kategori yang masih dipakai laporan. |
| FR-025 | Data Mahasiswa menyediakan pencarian nama/NIM, daftar akun, jumlah mahasiswa, dan tanggal pendaftaran. |
| FR-026 | Riwayat Laporan Admin menyediakan pencarian serta filter status, kategori, dan rentang tanggal untuk laporan yang telah dikelola. |
| FR-027 | Rekapitulasi menyediakan filter periode dan kategori, jumlah keseluruhan, jumlah per status, grafik distribusi per kategori, tabel laporan, dan ekspor/cetak. |
| FR-028 | Halaman Notifikasi Admin menampilkan laporan baru, badge belum dibaca, tautan ke detail, dan tindakan tandai dibaca. |
| FR-029 | Dashboard Admin menyediakan halaman Profil Admin, edit profil, ubah password, dan logout. |
