# Panduan Dasar Yii 2 Framework

Selamat datang di pembelajaran Yii 2 Framework! Dokumen ini akan menjelaskan konsep-konsep dasar, struktur folder, dan bagaimana aliran aplikasi (application lifecycle) berjalan di Yii.

## 1. Struktur Folder (Yii 2 Basic Template)

Aplikasi Yii 2 (Basic Template) memiliki struktur direktori sebagai berikut:

- `assets/` : Menyimpan file definisi asset (seperti bundel CSS/JS). Yii akan mempublikasikan asset ke web/assets.
- `commands/` : Berisi class-class controller untuk aplikasi console (Command Line Interface).
- `config/` : Berisi file konfigurasi aplikasi (konfigurasi web, console, koneksi database, dll).
- `controllers/` : Berisi class-class controller untuk aplikasi web. Controller berfungsi menangani request dari user.
- `mail/` : Menyimpan file view/template yang digunakan untuk mengirim email.
- `models/` : Berisi class-class model. Model biasanya merepresentasikan tabel di database atau form bisnis logic.
- `runtime/` : Direktori yang digunakan Yii untuk menyimpan file sementara saat runtime (seperti file log, cache). *Catatan: Folder ini harus writable oleh web server.*
- `tests/` : Menyimpan file-file testing (seperti unit test, functional test, acceptance test).
- `vendor/` : Direktori tempat Composer menyimpan library atau package pihak ketiga (termasuk core framework Yii sendiri).
- `views/` : Menyimpan file view (HTML/PHP). View berfungsi untuk menampilkan antarmuka pengguna (UI).
- `web/` : Berisi script utama (entry script) yaitu `index.php` dan file resource publik lainnya (CSS, gambar, JS yang bisa diakses langsung lewat browser). **Folder ini adalah document root untuk web server.**
- `yii` : Script executable yang digunakan untuk menjalankan aplikasi via console/terminal (misal: menjalankan migrasi database, membuat kode otomatis).

## 2. Alur Aplikasi (Application Lifecycle)

Penting untuk memahami bagaimana Yii menangani request dari user. Berikut adalah alur aplikasi berjalan secara umum (Siklus hidup request):

1. **User Request**: User membuka aplikasi melalui browser. Browser mengirim request ke entry script `web/index.php`.
2. **Entry Script**: `index.php` dijalankan. Script ini akan memuat file konfigurasi (`config/web.php`) dan membuat sebuah *instance* dari class `Application` (Aplikasi).
3. **Application**: Instance Aplikasi akan mengevaluasi request dan menentukan rute (route) mana yang diminta (contoh rute: `site/index`).
4. **Controller**: Berdasarkan rute, Aplikasi akan membuat instance dari **Controller** yang sesuai (misal: `SiteController`).
5. **Action**: Controller akan membuat instance dari **Action** yang diminta (misal: `actionIndex`) dan menjalankan filter-filter terkait (seperti Access Control untuk mengecek apakah user sudah login).
   - *Jika ada filter yang gagal (misal user belum login padahal halaman rahasia), proses akan berhenti di sini.*
6. **Eksekusi Action**: Jika semua filter lolos, kode di dalam Action akan dieksekusi.
7. **Model (Opsional)**: Di dalam Action, aplikasi mungkin akan berinteraksi dengan **Model** (misalnya mengambil data dari database).
8. **View**: Setelah data terkumpul, Action akan memanggil **View** (`render`) untuk menampilkan halaman, sambil mengirimkan data dari Model ke View tersebut.
9. **Response**: View akan menghasilkan kode HTML, kemudian memberikannya kembali ke komponen Response dari Aplikasi.
10. **Output ke User**: Komponen Response akan mengirimkan hasil akhir (HTML, header HTTP, dll) kembali ke browser user.

## 3. Konsep MVC (Model-View-Controller)

Yii mengadopsi pola desain arsitektur MVC secara ketat:

*   **Model**: Merepresentasikan data, aturan bisnis (business logic), dan aturan validasi. Di Yii, Model seringkali terhubung dengan tabel database menggunakan konsep ActiveRecord (`yii\db\ActiveRecord`).
*   **View**: Bertugas menampilkan antarmuka pengguna (UI). File view biasanya berupa kombinasi kode HTML dan sedikit PHP untuk menampilkan data dari Controller/Model.
*   **Controller**: Bertugas menerima input dari user, berinteraksi dengan Model (mengambil/menyimpan data), dan meneruskannya ke View untuk ditampilkan. Controller adalah "jembatan" antara Model dan View.

## 4. Konfigurasi (`config/web.php`)

File ini adalah jantung pengaturan aplikasi. Di sini Anda bisa mengatur:
- Koneksi Database (`db.php`)
- Komponen Aplikasi (seperti `request`, `cache`, `user`, `mailer`, `log`)
- Rute/URL Manager (jika ingin menggunakan Pretty URL seperti `/site/about` alih-alih `/index.php?r=site/about`)

## 5. Membuat Halaman Baru Secara Singkat

Untuk membuat sebuah halaman baru, Anda biasanya perlu melakukan 2 hal (minimal):
1. Buat **Action** baru di dalam sebuah Controller (misal tambahkan `public function actionHello()` di `SiteController.php`).
2. Buat file **View** baru yang sesuai dengan nama action tersebut (misal buat file `hello.php` di folder `views/site/`).

Selamat mengeksplorasi Yii Framework! Jika ada pertanyaan lebih lanjut tentang bagian spesifik, silakan tanyakan.
