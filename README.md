# Buku Tamu Kampus

## Identitas
- Nama: Ludia Kusuma Wijayanti
- NIM: A12.2025.07328
- Mata Kuliah: Pemrograman Web Dasar

## Deskripsi Proyek
Buku Tamu Kampus merupakan aplikasi web sederhana yang dibuat untuk menerima data pengunjung melalui formulir. Pengguna dapat mengisi nama, email, dan pesan. Data yang dikirim akan diproses menggunakan PHP dan ditampilkan kembali pada halaman hasil.

## Tujuan
Menerapkan penggunaan HTML, CSS, dan PHP dalam pembuatan formulir serta memahami proses pengiriman dan validasi data menggunakan metode POST.

## Teknologi yang Digunakan
- HTML
- CSS
- PHP
- XAMPP

## Persyaratan
- XAMPP
- Apache
- PHP 8.x
- Ekstensi mbstring

## Cara Menjalankan
1. Simpan folder `buku-tamu` di dalam folder `htdocs`.
2. Jalankan Apache melalui XAMPP.
3. Buka browser.
4. Masukkan alamat `http://localhost/buku-tamu/index.php`.

## Fitur dan Validasi
- Formulir nama, email, dan pesan.
- Nama wajib diisi dengan maksimal 80 karakter.
- Email wajib diisi, harus memiliki format yang valid, dan maksimal 120 karakter.
- Pesan wajib diisi dengan maksimal 500 karakter.
- Validasi data dilakukan menggunakan PHP.
- Data ditampilkan menggunakan pengamanan `htmlspecialchars()`.
- Data hanya ditampilkan dan tidak disimpan secara permanen.

## Hasil Pengujian
Pengujian dilakukan terhadap data kosong, format email, batas maksimal karakter, keamanan tampilan XSS, dan metode pengiriman GET.

Hasil pengujian menunjukkan bahwa validasi berjalan sesuai ketentuan. Data yang tidak valid ditolak, sedangkan data yang memenuhi batas karakter dapat diterima.

## Struktur File
- `index.php` – Halaman formulir buku tamu.
- `style.css` – Pengaturan tampilan halaman.
- `proses.php` – Pemrosesan dan validasi data.
- `README.md` – Dokumentasi proyek.

## Link Proyek
- GitHub: https://github.com/ludiakusuma07-art/buku-tamu-kampus
- Video Demonstrasi: (https://youtu.be/ZjkMujpiWOQ si=EkdR6NFhH2CAYPq7)