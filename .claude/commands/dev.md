Jalankan environment development SID Desa.

Lakukan langkah berikut:
1. Jalankan `php artisan serve` di background
2. Jalankan `npm run dev` di background
3. Tampilkan URL akses: http://localhost:8000 (web), http://localhost:8000/admin (admin), http://localhost:8000/warga (portal warga)
4. Ingatkan untuk menjalankan queue worker jika ada job pending: `php artisan queue:work`
