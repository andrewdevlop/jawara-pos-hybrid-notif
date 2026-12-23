JAWARA POS — PROJECT BARU (Hybrid Login & Access)

PENTING
- Ini project baru. Folder/project jawara-13 lama tidak diubah.
- Semua akun menggunakan satu database browser yang sama: jawara_pos_v1.
- PIN awal: Kasir 01=1111, Kasir 02=2222, Supervisor=3344, IT=2233, Manager=4455.
- Segera ganti PIN melalui Setelan setelah login IT/Manager.

INSTALASI
1. Ekstrak ZIP ke folder project baru.
2. Deploy folder ke hosting HTTPS (mis. Vercel) atau pasang sebagai PWA.
3. Untuk backup cloud, buka Setelan > Backup & Pemulihan sebagai IT/Manager.
4. Masukkan URL Web App Apps Script dan token yang benar, lalu simpan.
5. Backup cloud otomatis dikirim saat online setelah perubahan lokal (debounce 2,5 detik).
6. Offline: aplikasi tetap memakai localStorage tablet dan transaksi disimpan lokal; saat online, snapshot dikirim ke Drive.

BATASAN PENTING HYBRID
- localStorage berlaku per profil browser/perangkat. Data antar tablet memerlukan Apps Script endpoint yang mendukung restoreLatest dengan snapshot global branchId=jawara-global.
- Sinkronisasi snapshot tidak menyediakan penggabungan transaksi bersamaan (conflict-free merge). Gunakan satu tablet aktif untuk input transaksi pada satu waktu jika memakai satu ID global, atau tingkatkan backend menjadi event/transaction API sebelum beberapa tablet menulis bersamaan.
- Pengiriman backup melalui fetch no-cors hanya mengonfirmasi pengiriman browser, bukan verifikasi file tersimpan di Drive. Periksa Apps Script/Drive setelah pemasangan.
- Data lokal tidak otomatis dapat dipulihkan jika browser storage dihapus; lakukan backup Drive rutin.

DESAIN
Desain utama, warna, layout POS, menu, dan modul penjualan dipertahankan. Perubahan difokuskan pada login, hak akses, backup/restore, dan hybrid mode.
