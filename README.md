BankSampahKu - Sistem Bank Sampah Digital & Daur Ulang

Aplikasi desktop berbasis Java Swing dan MySQL untuk membantu petugas bank sampah mencatat setoran sampah, menghitung poin secara otomatis, mengelola data nasabah, dan memproses penukaran poin menjadi uang tunai, sembako, atau pulsa, lengkap dengan cetak struk.

Proyek ini dibuat sebagai tugas akhir mata kuliah Pemrograman Berorientasi Objek, Program Studi Sistem Informasi, Universitas Singaperbangsa Karawang (2026).

Screenshot
Login	Dashboard
Login	Dashboard
Setor Sampah	Nasabah
Setor Sampah	Nasabah
Tukar Poin	Mutasi Poin
Tukar Poin	Mutasi Poin
Cetak Struk
Struk
Fitur
Login admin dengan password ter-hash (SHA-256 + salt). Tombol masuk terkunci 30 detik setelah 5 kali gagal.
Dashboard berisi ringkasan jumlah nasabah, total berat sampah, saldo poin, rekap per kategori, dan aktivitas terbaru.
Pengelolaan nasabah: tambah, ubah, hapus, cari, kode nasabah otomatis (NSB-0001), dan mutasi poin.
Setor sampah: pilih kategori (plastik, kertas, logam), jenis, berat, dan kondisi. Poin dihitung otomatis dengan pratinjau sebelum disimpan.
Tukar poin menjadi tunai, sembako, atau pulsa, dengan validasi minimal poin dan saldo.
Cetak struk dengan pilihan kertas thermal 80 mm, thermal 58 mm, atau A4. Bisa dicetak atau disimpan sebagai gambar PNG.
Aturan Poin

Nilai dasar: 1 poin = Rp 1.

Kategori	Jenis dan tarif (poin/kg)	Aturan khusus
Plastik	Botol PET 4.000; Gelas Plastik 3.000; Kresek/Campur 1.000	Bersih dan terpilah mendapat bonus 20%
Kertas	Kardus 2.500; HVS/Arsip 3.000; Koran/Majalah 2.000	Dihitung per 0,5 kg (dibulatkan ke bawah); basah atau tercampur dipotong 30%
Logam	Aluminium 12.000; Besi 4.000; Tembaga 55.000	Kotor atau berkarat dipotong 10%; setoran minimal 5 kg mendapat bonus 500 poin
Penukaran	Minimal poin	Nilai tukar
Tunai	10.000	1 poin = Rp 1
Sembako	25.000	1 poin = Rp 1,05 (bonus 5%)
Pulsa	5.000	1 poin = Rp 1
Teknologi
Java (JDK 17 atau lebih baru), Java Swing, dan Java2D
MySQL (melalui XAMPP) dan phpMyAdmin
JDBC dengan MySQL Connector/J
Visual Studio Code dengan Extension Pack for Java
Konsep PBO yang Diterapkan
Encapsulation: atribut private dengan setter yang memvalidasi data.
Inheritance: SampahPlastik, SampahKertas, SampahLogam mewarisi KategoriSampah; Setoran dan Penarikan mewarisi Transaksi.
Polymorphism: setiap kategori sampah meng-override konversiPoin() dengan aturannya sendiri.
Abstraction: interface Konversi serta abstract class KategoriSampah dan Transaksi.
Enum, generic (Pasangan<K, V>), Collections Framework, nested class, dan exception handling.
Struktur Proyek
.
├── src/banksampah/
│   ├── Main.java
│   ├── model/      (Nasabah, Setoran, Penarikan, KategoriSampah, dll.)
│   ├── dao/        (akses data ke MySQL)
│   ├── db/         (Koneksi)
│   ├── service/    (BankSampahService)
│   ├── util/       (Format, Keamanan, Struk, Pasangan)
│   └── view/       (LoginFrame, MainFrame, StrukDialog)
├── lib/            (MySQL Connector/J)
├── database/       (bank_sampah_db.sql)
├── screenshots/
└── .vscode/

Arsitektur aplikasi berlapis: view → service → dao → db, dengan model sebagai representasi data.

Cara Menjalankan
Kebutuhan
JDK 17 atau lebih baru
XAMPP (MySQL aktif) atau MySQL server lain
MySQL Connector/J (sudah ada di folder lib/)
Langkah
Clone repository
bash
git clone https://github.com/Belvadh-bit/Belva-Dhia-Haqqina-BankSampahKu.git
Nyalakan MySQL lewat XAMPP Control Panel.
Import database. Buka phpMyAdmin, buat database bank_sampah_db, lalu import file database/bank_sampah_db.sql.
Cek koneksi. Bawaan XAMPP (user root, tanpa password) sudah sesuai. Jika berbeda, ubah di src/banksampah/db/Koneksi.java, atau jalankan dengan system property db.url, db.user, dan db.pass.
Jalankan aplikasi.
Lewat VS Code: buka folder proyek, lalu jalankan konfigurasi Jalankan BankSampahKu (atau buka src/banksampah/Main.java dan klik Run).
Lewat terminal (Windows):
bash
dir /s /b src\*.java > sources.txt
javac -cp "lib/*" -d bin @sources.txt
java -cp "bin;lib/*" banksampah.Main
Login
Username: [ISI username admin dari data contoh di database/bank_sampah_db.sql]
Password: [ISI password admin]
Pengujian

Pengujian dilakukan dengan metode Black Box Testing pada 9 skenario (login, dashboard, data nasabah, setoran sampah, penukaran poin, dan cetak struk). Seluruh skenario berjalan sesuai harapan.

Pengembangan Selanjutnya
Laporan transaksi berdasarkan periode tertentu
Penyempurnaan tampilan aplikasi
Fitur pencadangan data
Tim Pengembang

Kelompok 7, Program Studi Sistem Informasi, Universitas Singaperbangsa Karawang.

Belva Dhia Haqqina: github.com/Belvadh-bit
Ramzi Arashyi Andana Kanz

Dosen pengampu: Taufik Ridwan, M.T.

Data pada database adalah data contoh untuk keperluan simulasi.
