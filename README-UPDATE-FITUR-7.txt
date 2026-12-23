JAWARA POS HYBRID — UPDATE FITUR 7

Penambahan:
- Notifikasi pesanan QR baru berbunyi dan menampilkan pop-up di tablet kasir.
- Notifikasi berjalan pada semua halaman selama aplikasi POS terbuka dan polling QR aktif.
- Pengaturan di menu Pengaturan: ON/OFF (Mute/Unmute), bunyi Ting!, Ding Dong, atau suara “Ada Order Baru!”, serta volume Kecil/Sedang/Kencang.
- Pengaturan tersimpan lokal pada tablet kasir.
- Bunyi nada dibuat langsung oleh aplikasi menggunakan Web Audio API; suara ucapan “Ada Order Baru!” memakai berkas WAV yang ditanam langsung di dalam aplikasi. Tidak membutuhkan file suara eksternal atau pengaturan volume nada dering tablet.
- Notifikasi dipicu saat order QR baru masuk sebagai pesanan berjalan. Pesanan QR tetap belum menjadi omzet sampai diselesaikan/dibayar di kasir.

Catatan PWA:
Browser Android dapat membatasi pemutaran audio otomatis sebelum interaksi pertama pengguna. Setelah membuka POS, lakukan satu interaksi (misalnya tekan Uji Bunyi atau simpan pengaturan suara) agar audio diizinkan oleh Chrome. Selanjutnya notifikasi berjalan selama aplikasi tetap terbuka di foreground.

Update ini hanya menambahkan fitur notifikasi QR dan memperbarui versi cache service worker. File menu, foto menu, database, QR Order, dan fitur lama tetap disertakan.
