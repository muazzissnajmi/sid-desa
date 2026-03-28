Reset database dan isi ulang dengan data dummy.

Lakukan langkah berikut secara berurutan:
1. Jalankan `php artisan migrate:fresh --seed`
2. Tampilkan kredensial akun default yang dibuat seeder:
   - Admin: email & password dari UserSeeder
   - Contoh NIK warga untuk test login portal
3. Ingatkan untuk jalankan `php artisan storage:link` jika belum ada symlink
