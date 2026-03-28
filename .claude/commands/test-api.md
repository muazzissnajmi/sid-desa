Test semua endpoint REST API dengan curl dan tampilkan hasilnya.

Lakukan secara berurutan:
1. Test login mobile: `curl -X POST http://localhost:8000/api/v1/auth/login -H "Content-Type: application/json" -d '{"nik":"[nik_dari_seeder]","password":"password"}'`
2. Simpan token dari response, lalu test:
   - GET /api/v1/profil dengan Bearer token
   - GET /api/v1/pengumuman dengan Bearer token
   - GET /api/v1/lapak/produk dengan Bearer token
3. Test API kabupaten: GET /api/v1/kabupaten/statistik/penduduk dengan header X-API-Key
4. Tampilkan ringkasan: endpoint mana yang OK ✓ dan mana yang gagal ✗
