WEBSITE PEMESANAN BOUQUET — PANDUAN SINGKAT

1. Buka file index.html menggunakan browser (Chrome/Edge).
2. Website dapat berjalan langsung tanpa instalasi atau server.
3. Untuk mengganti nama toko, cari teks [Nama Brand] di index.html lalu ganti.
4. Untuk mengatur WhatsApp admin, cari dua baris berikut di bagian script:
   const phone='6281234567890';
   Ganti dengan nomor WhatsApp admin format internasional tanpa tanda + atau spasi.
   Contoh nomor Indonesia: 6281234567890.
5. Ganti Instagram @yourinstagram dan nomor contoh di bagian footer.
6. Harga contoh yang digunakan:
   Basic Rp69.000 | Standard Rp89.000 | Premium Rp129.000 | Custom mulai Rp109.000.
7. Katalog dan foto produk merupakan contoh. Ganti foto, nama, deskripsi, dan harga
   pada array `products` di bagian JavaScript sesuai produk asli.

FITUR:
- Responsive untuk desktop dan HP
- Katalog dan filter kategori
- Keranjang belanja dengan tambah/kurang jumlah dan hapus produk
- Keranjang tersimpan di browser (localStorage)
- Form detail pemesanan
- Ringkasan pesanan yang diarahkan ke WhatsApp
- Form konsultasi custom bouquet
- FAQ dan informasi toko

CATATAN:
Website ini adalah frontend statis. Belum memiliki database, dashboard admin,
login, payment gateway, atau pencatatan pesanan terpusat. Nomor WhatsApp pada
kode masih nomor contoh dan WAJIB diganti sebelum dipublikasikan.
