Template Proyek AICC Livewire 3

Ini adalah template standar untuk proyek di PT AICC yang menggunakan Laravel dan Livewire v3, dengan layout admin Bootstrap (Nazox) yang sudah terintegrasi.

Cara Penggunaan Template

Jangan meng-clone repositori ini secara langsung. Repositori ini hanya berfungsi sebagai template.

Klik tombol "Use this template" pada halaman GitHub.

Pilih "Create a new repository".

Beri nama untuk repositori proyek baru Anda (misalnya: proyek-klien-xyz).

Clone repositori proyek baru tersebut, bukan repositori template ini.
1. Masuk ke Folder Proyek
cd nama-proyek-baru-anda

2. Salin File Konfigurasi (.env)
cp .env.example .env

3. Instal Dependensi PHP (Composer)
composer install

4. Buat Kunci Aplikasi (Generate Key)
php artisan key:generate

5. Konfigurasi Database Buka file .env dan atur koneksi database Anda (DB_DATABASE, DB_USERNAME, DB_PASSWORD).

6. Instal Dependensi JavaScript (NPM) (Layout admin ini memerlukan aset JS/CSS yang harus di-compile)
npm install

7. Jalankan Migrasi Database (Hanya jika Anda menambahkan migrasi baru)
php artisan migrate

🖥️ Menjalankan Server Pengembangan
Anda perlu menjalankan dua server secara bersamaan di dua terminal terpisah:

Terminal 1 (Untuk Server Laravel):
php artisan serve
Terminal 2 (Untuk Aset/Vite):
npm run dev
Sekarang, buka http://127.0.0.1:8000 di browser Anda.
