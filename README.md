# Monthly Tracker

Aplikasi pencatat keuangan rumah tangga bulanan. Semuanya ada dalam satu file `index.html`, tanpa instalasi.

## Fitur

- **Ceklist bulanan.** Pos pengeluaran dikelompokkan per kategori. Centang pos yang sudah dibayar.
- **Catat pengeluaran sebenarnya.** Ketuk nama pos untuk menambah catatan belanja (nominal dan keterangan), lalu sisanya langsung kelihatan.
- **Ringkasan.** Menampilkan sisa uang bulan ini, total pemasukan, total anggaran, dan peringatan kalau anggaran melebihi pemasukan.
- **Atur anggaran.** Ubah, tambah, atau hapus pemasukan, kategori, dan pos.
- **Pindah bulan dan riwayat.** Tiap bulan punya ceklist sendiri. Tab Riwayat menampilkan sisa atau kekurangan tiap bulan.

## Penyimpanan

- Kalau dibuka sebagai artifact di Claude, data tersimpan privat di akun Claude pemiliknya dan bisa dibuka dari perangkat mana pun.
- Kalau dibuka langsung di browser (misalnya lewat GitHub Pages), data tersimpan di browser perangkat itu saja (`localStorage`).

## Data contoh

Anggaran di kode (`const DEF`) memakai angka contoh. Angka asli tidak disimpan di repo ini. Ganti angkanya lewat tab **Atur anggaran** di aplikasi.
