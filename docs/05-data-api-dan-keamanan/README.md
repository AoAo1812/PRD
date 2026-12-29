# Bagian 5 — Data, API, dan Keamanan

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 4 — Aturan Bisnis dan Alur](../04-aturan-bisnis-dan-alur/README.md) · Berikutnya: [Bagian 6 — Non-Fungsional dan Notifikasi](../06-nonfungsional-dan-notifikasi/README.md)

## 11. Data dan Relasi

| Entitas | Atribut utama | Relasi dan kegunaan |
| --- | --- | --- |
| `pengguna` | `id_pengguna`, `nama`, `nim`, `email`, `email_cadangan`, `password`, `nomor_telepon`, `foto_profil`, `role`, `created_at` | Mahasiswa membuat laporan; Admin membuat riwayat status dan tindak lanjut. `role` bernilai `mahasiswa` atau `admin`. Password disimpan dalam bentuk hash. |
| `reset_password` | `id_reset`, `id_pengguna`, `token`, `kedaluwarsa_at`, `sudah_dipakai` | Token terhubung ke pengguna dan hanya berlaku dalam masa yang ditentukan. |
| `kategori` | `id_kategori`, `nama_kategori`, `deskripsi` | Satu kategori dapat digunakan banyak laporan. |
| `laporan` | `id_laporan`, `id_pengguna`, `id_kategori`, `judul`, `lokasi`, `deskripsi`, `status`, `tanggal_lapor`, `diperbarui_at` | Terhubung ke pelapor dan kategori. Menjadi induk foto, riwayat status, tindak lanjut, dan notifikasi. |
| `foto_laporan` | `id_foto`, `id_laporan`, `file_path` | Satu laporan dapat memiliki nol sampai empat foto. |
| `riwayat_status` | `id_riwayat`, `id_laporan`, `id_pengguna`, `status`, `keterangan`, `waktu` | Catatan perubahan status; `id_pengguna` menunjuk Admin, dan dapat kosong untuk status awal sistem. |
| `tindak_lanjut` | `id_tindak_lanjut`, `id_laporan`, `id_pengguna`, `catatan`, `tanggal` | Catatan perkembangan yang ditambahkan Admin. |
| `notifikasi` | `id_notifikasi`, `id_pengguna`, `id_laporan`, `pesan`, `sudah_dibaca`, `waktu` | Notifikasi ditujukan ke Admin atau mahasiswa terkait laporan. |
| `pesan_kontak` | `id_pesan`, `nama`, `email`, `subjek`, `pesan`, `dikirim_at` | Data mandiri dari formulir Contact. |

Semua relasi menggunakan foreign key. Penghapusan kategori yang direferensikan laporan ditolak. Kebijakan retensi dan penghapusan akun/laporan masih perlu diputuskan sebelum implementasi produksi.

## 12. API dan Kontrak Sistem

Nama path berikut bersifat rancangan kebutuhan dan dapat disesuaikan dengan konvensi stack yang dipilih.

| Area | Operasi yang diperlukan | Otorisasi |
| --- | --- | --- |
| Autentikasi | Register, login mahasiswa/Admin, logout, permintaan reset, penggunaan token reset | Publik atau akun sesuai operasi |
| Profil | Baca/perbarui profil, ubah password | Pengguna terautentikasi; hanya profil sendiri |
| Kategori publik | Daftar kategori aktif | Publik atau mahasiswa |
| Laporan | Buat, daftar, detail, pencarian, filter, pagination | Mahasiswa hanya data sendiri; Admin semua data |
| Pengelolaan laporan | Verifikasi/tolak, tambah tindak lanjut, ubah status, hasil penanganan | Admin |
| Notifikasi | Daftar, tandai dibaca, tandai semua dibaca | Pemilik notifikasi |
| Kategori Admin | Daftar, tambah, ubah, hapus | Admin |
| Data mahasiswa | Daftar, cari, detail | Admin |
| Rekap | Filter periode/kategori, metrik dan tabel | Admin |
| Kontak | Kirim pesan kontak | Publik |

Kegagalan validasi dan otorisasi harus menghasilkan respons terstruktur dengan pesan yang dapat dipahami pengguna. Stack dan format kontrak HTTP final ditentukan pada tahap keputusan teknis.

## 13. Validasi dan Penanganan Tidak Normal

- Judul, kategori, lokasi, dan deskripsi wajib diisi; panjang minimum/maksimum ditetapkan dan divalidasi di klien serta server.
- Format email, keunikan email/NIM, kecocokan password, dan izin role divalidasi di server.
- Foto dibatasi JPG/PNG/WEBP, maksimal 5 MB per foto, paling banyak empat berkas. Berkas yang ditolak tidak disimpan.
- Admin tidak dapat menolak laporan tanpa alasan atau menyelesaikan laporan tanpa hasil penanganan.
- Permintaan perubahan serentak tidak boleh menimpa riwayat yang sudah tercatat; perubahan ditolak atau diselesaikan secara transaksional.
- Token reset yang kedaluwarsa atau telah dipakai ditolak.
- Pengguna tanpa sesi diarahkan ke login. Mahasiswa yang mencoba aksi Admin menerima penolakan akses; Admin yang mencoba melihat laporan mahasiswa tetap mengikuti aturan akses yang berlaku untuk Admin.
- Gangguan penyimpanan, unggahan, atau notifikasi ditampilkan sebagai pesan ramah pengguna. Informasi stack trace atau rahasia sistem tidak ditampilkan.

## 14. Keamanan dan Privasi

- Seluruh halaman dan operasi dibatasi berdasarkan role `mahasiswa` atau `admin` di server, bukan hanya dengan menyembunyikan menu di browser.
- Mahasiswa hanya menerima data laporan, foto, dan notifikasi miliknya. Admin dapat mengakses data untuk pengelolaan.
- Password menggunakan algoritma hashing yang sesuai; token reset disimpan secara aman, dibatasi masa berlaku, dan sekali pakai.
- Sesi menggunakan cookie aman/HttpOnly atau mekanisme sesi setara; koneksi produksi menggunakan HTTPS.
- Input teks dibatasi panjangnya, dinormalisasi, dan di-escape saat ditampilkan untuk mencegah injeksi/XSS.
- Unggahan divalidasi dari tipe, ukuran, dan isi berkas; nama file disimpan secara aman dan tidak menerima path dari pengguna.
- Data kontak dan informasi akun hanya ditampilkan kepada peran yang membutuhkannya.
- Aktivitas perubahan status dan tindak lanjut dapat ditelusuri ke Admin, waktu, serta isi perubahan.
