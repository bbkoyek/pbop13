CARA MENJALANKAN DI NETBEANS
1. Ekstrak zip.
2. Nyalakan MySQL (XAMPP), lalu import database.sql lewat phpMyAdmin.
3. NetBeans: File > Open Project > pilih folder LatihanMinimarket.
4. Klik kanan proyek > Build (butuh internet saat pertama kali,
   untuk mengunduh driver MySQL).
5. Klik Run (F6), lalu ketik input di jendela Output.

Pengaturan default: user "root", password kosong (ubah di KoneksiDB.java).

CONTOH INPUT
BRG001, Aqua 600ml, 3000, 50, MBR001, Y, 1, Tunai

CATATAN
- Kode member apa pun yang tidak kosong dianggap member (diskon 10%).
- Roti (BRG002, Rp 6.000) ditambahkan oleh database.sql untuk paket bundling.
