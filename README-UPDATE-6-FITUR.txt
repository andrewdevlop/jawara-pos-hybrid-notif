JAWARA POS HYBRID — PEMBARUAN 6 FITUR
Project baru: JAWARA_POS_PROJECT_BARU

PERUBAHAN
1. HPP / modal ditetapkan 35% dari harga jual untuk setiap menu.
   - HPP per item disimpan pada setiap transaksi.
   - Riwayat transaksi menampilkan estimasi untung setelah HPP.
   - Laporan harian, laporan laba, PDF, dan grafik menggunakan HPP 35%.
   - Laba bersih laporan harian tetap mengurangi pengeluaran operasional.

2. Edit transaksi dibatasi maksimal 1 x 24 jam sejak transaksi dibuat dan hanya satu kali.
   - Form edit menyediakan tanggal dan jam yang dicetak pada struk.
   - Tanggal/jam asli pembuatan tetap disimpan sebagai acuan batas edit.
   - Proses koreksi tetap memerlukan PIN revisi dan pencatatan audit.

3. Nama tampilan akun Kasir 01 dan Kasir 02 dapat diubah dari Pengaturan.
   - Kunci akun dan PIN tetap menggunakan identitas akun asal.
   - Nama tampilan baru digunakan pada login dan transaksi berikutnya.

4. Data Restoran dipindahkan ke bagian Pengaturan yang tertutup (details / dapat dibuka).
   - Bahasa informal pada bagian Data Restoran/PDF diperbaiki menjadi bahasa formal.

5. PDF laporan disusun ulang untuk A4 satu halaman dengan kop kecil, margin dan jarak ringkas,
   tabel bergaris, ringkasan omzet, HPP, pengeluaran, laba, metode pembayaran, kategori biaya,
   dan daftar produk terjual.

6. Grafik penjualan ditambahkan pada bagian Laporan.
   - Pilihan agregasi Harian, Mingguan, dan Bulanan.
   - Batang omzet, garis omzet dan garis keuntungan setelah HPP serta pengeluaran.
   - Ringkasan periode terbaik, rata-rata, total omzet, dan total untung.

PEMASANGAN
- Ini adalah project baru. Unggah isi folder JAWARA_POS_PROJECT_BARU ke project Vercel baru.
- Jangan menimpa project lama jawara-13.
- Setelah deploy, buka aplikasi dan lakukan pengujian pada salinan data terlebih dahulu.
- Cache Service Worker dinaikkan ke v3 agar perangkat mengambil aset versi baru.

CATATAN PENTING
- HPP 35% merupakan estimasi tetap berdasarkan harga jual, bukan kalkulasi resep bahan baku aktual.
- Laba bersih laporan dihitung sebagai omzet setelah diskon dikurangi HPP dan pengeluaran operasional.
- Batas 1 x 24 jam dihitung dari createdAt transaksi. Transaksi lama yang tidak memiliki createdAt
  menggunakan tanggal transaksi sebagai perkiraan waktu awal, sehingga pengujian data lama perlu dilakukan.
- Pengujian sintaks seluruh 36 blok script inline berhasil. Pengujian langsung transaksi, cetak PDF,
  sinkronisasi Google Drive, dan printer Bluetooth pada tablet belum dilakukan.
- Foto menu yang tersimpan di database lokal tidak dihapus atau diubah oleh pembaruan ini.
