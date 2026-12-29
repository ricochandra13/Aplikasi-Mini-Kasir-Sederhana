# Aplikasi Mini Kasir Sederhana

Aplikasi kasir desktop untuk usaha makanan kecil. Dibuat dengan Java Swing di NetBeans, dengan MySQL sebagai basis datanya.

![Halaman pemesanan](image/order.png)

<details>
<summary>Tampilan lain</summary>

![Halaman login](image/login.png)
![Halaman admin](image/admin.png)

</details>

## Yang dibutuhkan

- JDK 8 atau lebih baru
- [NetBeans](https://netbeans.apache.org/)
- [XAMPP](https://www.apachefriends.org/download.html), atau server MySQL lain

## Menjalankan

1. Nyalakan MySQL, lalu buat database bernama `kasir`.
2. Impor [`kasir.sql`](kasir.sql) ke database itu.
3. Buka folder proyek ini di NetBeans, lalu jalankan.

Pengaturan koneksi database ada di [`src/kasir/Koneksi.java`](src/kasir/Koneksi.java). Akun `admin` di `kasir.sql` hanya contoh, jadi ganti kata sandinya kalau aplikasinya dipakai sungguhan.

## Kontributor

- [Kuze](https://github.com/ricochandra13)
- [Nurul Aulia Dewi](https://github.com/napanapad), desain

## Lisensi

[GPL-3.0](LICENSE)
