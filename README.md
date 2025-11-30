Muhammad Hilbran Akmal Abrar
5025241052
Pweb

---

# Sistem Pendaftaran Siswa Baru (SMK Coding)

## Deskripsi Proyek
Repository ini berisi *source code* untuk aplikasi berbasis web yang dirancang sebagai **Sistem Pendaftaran Siswa Baru** untuk SMK Coding. Aplikasi ini dibangun dengan menerapkan konsep **CRUD (Create, Read, Update, Delete)** sederhana.

Sistem ini memungkinkan pengelolaan data calon siswa secara digital, mulai dari pengisian formulir pendaftaran, penyimpanan ke database terpusat, hingga fitur pengeditan dan penghapusan data pendaftar oleh administrator.

## Tujuan Pengembangan
1.  **Digitalisasi:** Menggantikan metode pendaftaran manual menjadi formulir digital yang efisien.
2.  **Sentralisasi Data:** Mengelola seluruh data pendaftar dalam satu wadah database (MySQL) yang terstruktur.
3.  **Kemudahan Admin:** Menyediakan antarmuka yang simpel untuk memudahkan pengelolaan (manajemen) data siswa.

## Fitur Utama
Aplikasi ini memiliki fungsionalitas inti sebagai berikut:

* **Pendaftaran Baru (Create):** Formulir input data siswa yang diproses menggunakan metode `POST` dan disimpan ke database.
* **Lihat Pendaftar (Read):** Menampilkan rekapitulasi seluruh data siswa dalam format tabel, lengkap dengan penghitung jumlah total pendaftar.
* **Perbarui Data (Update):** Fitur untuk menyunting informasi siswa yang sudah masuk, dengan formulir yang otomatis terisi data lama (*pre-filled*).
* **Hapus Data (Delete):** Menghapus entri siswa dari database berdasarkan ID yang dipilih.
* **Notifikasi Status:** Memberikan umpan balik visual (*feedback*) di halaman utama apakah proses pendaftaran Sukses atau Gagal.

## Rencana Implementasi & Teknologi

### Front-End
* **Bahasa:** HTML5
* **Komponen Halaman:**
    * `index.php`: Halaman beranda dan pusat notifikasi status.
    * `form-daftar.php`: Antarmuka formulir pendaftaran (menggunakan input text, textarea, radio button, select).
    * `list-siswa.php`: Tampilan data dalam bentuk tabel HTML.
    * `form-edit.php`: Formulir dinamis untuk mengedit data.

### Back-End
* **Bahasa:** PHP (Native/Procedural)
* **Database:** MySQL
* **Koneksi:** Menggunakan driver `mysqli` (`config.php`).
* **Logika Bisnis:**
    * Eksekusi *query* SQL (INSERT, SELECT, UPDATE, DELETE) ditangani oleh file proses terpisah (`proses-pendaftaran.php`, `proses-edit.php`, `hapus.php`).

### Skema Database
* **Nama Database:** `pendaftaran_siswa`
* **Tabel:** `calon_siswa`
    * `id` (INT, Primary Key, Auto Increment)
    * `nama` (VARCHAR)
    * `alamat` (VARCHAR)
    * `jenis_kelamin` (VARCHAR)
    * `agama` (VARCHAR)
    * `sekolah_asal` (VARCHAR)

---

## Analisis Ruang Lingkup & Teknis

Berikut adalah analisis mendalam mengenai cakupan fitur dan keamanan sistem saat ini:

### 1. Pengelolaan Data
**Status: Tersedia (Basic)**
Implementasi CRUD berjalan penuh berinteraksi dengan tabel `calon_siswa`. Operasi database dilakukan menggunakan eksekusi *query* SQL mentah melalui fungsi `mysqli_query`.

### 2. Logika Bisnis
**Status: Sederhana**
Alur logika aplikasi didesain linear: *Input User -> Pemrosesan Data -> Redirect Halaman*. Proteksi akses hanya sebatas pengecekan `isset(...)` untuk memastikan file proses tidak diakses secara langsung tanpa data.

### 3. Autentikasi dan Keamanan
**Status: Tidak Tersedia (High Risk)**
* **Autentikasi:** Tidak terdapat sistem *login* atau manajemen *session*. Aplikasi terbuka untuk umum, sehingga siapa pun yang memiliki URL dapat memanipulasi data.
* **Vulnerability:** Kode saat ini rentan terhadap **SQL Injection**. Variabel dari input pengguna (seperti `$_GET['id']` atau `$_POST`) dimasukkan secara langsung ke dalam string *query* SQL tanpa sanitasi atau penggunaan *Prepared Statements*.

### 4. API (Application Programming Interface)
**Status: Tidak Tersedia**
Aplikasi bersifat *Monolithic* (berdiri sendiri). Tidak ada integrasi dengan layanan pihak ketiga (seperti *Payment Gateway*) dan tidak menyediakan *endpoint* REST API untuk dikonsumsi oleh aplikasi lain (seperti aplikasi mobile).
