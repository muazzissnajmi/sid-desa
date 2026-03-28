# FOLDER_STRUCTURE.md — Struktur Project Lengkap

```
sid-desa/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── UserController.php
│   │   │   │   ├── Kependudukan/
│   │   │   │   │   ├── PendudukController.php
│   │   │   │   │   ├── KeluargaController.php
│   │   │   │   │   ├── MutasiController.php
│   │   │   │   │   ├── WilayahController.php
│   │   │   │   │   └── KelompokController.php
│   │   │   │   ├── Surat/
│   │   │   │   │   ├── TemplateController.php
│   │   │   │   │   ├── CetakController.php
│   │   │   │   │   └── ArsipController.php
│   │   │   │   ├── Keuangan/
│   │   │   │   │   ├── ApbdesController.php
│   │   │   │   │   └── LaporanController.php
│   │   │   │   ├── Sosial/
│   │   │   │   │   ├── ProgramBantuanController.php
│   │   │   │   │   └── PenerimaBantuanController.php
│   │   │   │   ├── Website/
│   │   │   │   │   ├── ArtikelController.php
│   │   │   │   │   ├── GaleriController.php
│   │   │   │   │   └── PengumumanController.php
│   │   │   │   ├── Lapak/
│   │   │   │   │   ├── PenjualController.php
│   │   │   │   │   └── ProdukController.php
│   │   │   │   ├── PengaduanController.php
│   │   │   │   └── ApiKeyController.php
│   │   │   │
│   │   │   ├── Web/
│   │   │   │   ├── BerandaController.php
│   │   │   │   ├── ArtikelController.php
│   │   │   │   ├── GaleriController.php
│   │   │   │   └── LapakController.php
│   │   │   │
│   │   │   ├── Warga/
│   │   │   │   ├── AuthController.php
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── ProfilController.php
│   │   │   │   ├── PermohonanSuratController.php
│   │   │   │   └── PengaduanController.php
│   │   │   │
│   │   │   └── Api/
│   │   │       └── V1/
│   │   │           ├── Mobile/
│   │   │           │   ├── AuthController.php
│   │   │           │   ├── ProfilController.php
│   │   │           │   ├── SuratController.php
│   │   │           │   ├── PengumumanController.php
│   │   │           │   ├── PengaduanController.php
│   │   │           │   └── LapakController.php
│   │   │           └── Kabupaten/
│   │   │               └── StatistikController.php
│   │   │
│   │   ├── Middleware/
│   │   │   └── ApiKeyMiddleware.php
│   │   │
│   │   ├── Requests/               # Form request validation
│   │   │   ├── StorePendudukRequest.php
│   │   │   ├── StoreSuratRequest.php
│   │   │   └── ...
│   │   │
│   │   └── Resources/              # API JSON Resources
│   │       ├── PendudukResource.php
│   │       ├── SuratResource.php
│   │       ├── PengumumanResource.php
│   │       └── ...
│   │
│   ├── Models/
│   │   ├── User.php
│   │   ├── Wilayah.php
│   │   ├── Penduduk.php
│   │   ├── Keluarga.php
│   │   ├── KeluargaAnggota.php
│   │   ├── MutasiPenduduk.php
│   │   ├── Kelompok.php
│   │   ├── KelompokAnggota.php
│   │   ├── SuratTemplate.php
│   │   ├── SuratTerbit.php
│   │   ├── Apbdes.php
│   │   ├── ProgramBantuan.php
│   │   ├── PenerimaBantuan.php
│   │   ├── Artikel.php
│   │   ├── Galeri.php
│   │   ├── Pengumuman.php
│   │   ├── Pengaduan.php
│   │   ├── PermohonanSurat.php
│   │   ├── LapakKategori.php
│   │   ├── LapakPenjual.php
│   │   ├── LapakProduk.php
│   │   └── ApiKey.php
│   │
│   ├── Services/
│   │   ├── SuratService.php        # generate nomor, render variabel, PDF
│   │   ├── StatistikService.php    # agregasi data penduduk
│   │   └── LapakService.php
│   │
│   └── Providers/
│       └── AppServiceProvider.php
│
├── database/
│   ├── migrations/
│   │   ├── 2026_01_01_000001_create_wilayah_table.php
│   │   ├── 2026_01_01_000002_create_keluarga_table.php
│   │   ├── 2026_01_01_000003_create_penduduk_table.php
│   │   ├── 2026_01_01_000004_create_keluarga_anggota_table.php
│   │   ├── 2026_01_01_000005_create_mutasi_penduduk_table.php
│   │   ├── 2026_01_01_000006_create_kelompok_table.php
│   │   ├── 2026_01_01_000007_create_kelompok_anggota_table.php
│   │   ├── 2026_01_01_000008_create_surat_template_table.php
│   │   ├── 2026_01_01_000009_create_surat_terbit_table.php
│   │   ├── 2026_01_01_000010_create_apbdes_table.php
│   │   ├── 2026_01_01_000011_create_program_bantuan_table.php
│   │   ├── 2026_01_01_000012_create_penerima_bantuan_table.php
│   │   ├── 2026_01_01_000013_create_artikel_table.php
│   │   ├── 2026_01_01_000014_create_galeri_table.php
│   │   ├── 2026_01_01_000015_create_pengumuman_table.php
│   │   ├── 2026_01_01_000016_create_pengaduan_table.php
│   │   ├── 2026_01_01_000017_create_permohonan_surat_table.php
│   │   ├── 2026_01_01_000018_create_lapak_kategori_table.php
│   │   ├── 2026_01_01_000019_create_lapak_penjual_table.php
│   │   ├── 2026_01_01_000020_create_lapak_produk_table.php
│   │   └── 2026_01_01_000021_create_api_keys_table.php
│   │
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── WilayahSeeder.php       # data awal dusun/RW/RT
│       ├── RoleSeeder.php          # roles & permissions
│       ├── UserSeeder.php          # akun admin default
│       └── SuratTemplateSeeder.php # template surat umum
│
├── resources/
│   ├── js/
│   │   ├── types/
│   │   │   ├── models.ts           # interface semua model
│   │   │   ├── api.ts              # tipe API response
│   │   │   └── inertia.d.ts        # augment Inertia PageProps
│   │   │
│   │   ├── layouts/
│   │   │   ├── AdminLayout.vue
│   │   │   ├── WebLayout.vue
│   │   │   └── WargaLayout.vue
│   │   │
│   │   ├── components/
│   │   │   ├── ui/                 # shadcn-vue (generated)
│   │   │   │   ├── button/
│   │   │   │   ├── input/
│   │   │   │   ├── table/
│   │   │   │   ├── dialog/
│   │   │   │   ├── badge/
│   │   │   │   ├── card/
│   │   │   │   ├── tabs/
│   │   │   │   ├── toast/
│   │   │   │   └── pagination/
│   │   │   ├── admin/
│   │   │   │   ├── DataTable.vue   # tabel generik + filter + pagination
│   │   │   │   ├── StatCard.vue    # kartu widget dashboard
│   │   │   │   ├── SuratEditor.vue # TipTap editor dengan toolbar variabel
│   │   │   │   ├── FotoUpload.vue  # upload + preview foto
│   │   │   │   └── ConfirmDialog.vue
│   │   │   └── web/
│   │   │       ├── ArticleCard.vue
│   │   │       └── ProdukCard.vue
│   │   │
│   │   ├── pages/
│   │   │   ├── Admin/
│   │   │   │   ├── Dashboard.vue
│   │   │   │   ├── Kependudukan/
│   │   │   │   │   ├── Penduduk/
│   │   │   │   │   │   ├── Index.vue
│   │   │   │   │   │   ├── Create.vue
│   │   │   │   │   │   ├── Edit.vue
│   │   │   │   │   │   └── Show.vue
│   │   │   │   │   ├── Keluarga/
│   │   │   │   │   │   ├── Index.vue
│   │   │   │   │   │   ├── Create.vue
│   │   │   │   │   │   ├── Edit.vue
│   │   │   │   │   │   └── Show.vue  # + daftar anggota
│   │   │   │   │   ├── Mutasi/
│   │   │   │   │   │   └── Index.vue
│   │   │   │   │   ├── Wilayah/
│   │   │   │   │   │   └── Index.vue
│   │   │   │   │   └── Kelompok/
│   │   │   │   │       ├── Index.vue
│   │   │   │   │       └── Show.vue  # + anggota
│   │   │   │   ├── Surat/
│   │   │   │   │   ├── Template/
│   │   │   │   │   │   ├── Index.vue
│   │   │   │   │   │   ├── Create.vue
│   │   │   │   │   │   └── Edit.vue
│   │   │   │   │   ├── Cetak/
│   │   │   │   │   │   └── Index.vue  # cari penduduk → pilih template → cetak
│   │   │   │   │   └── Arsip/
│   │   │   │   │       └── Index.vue
│   │   │   │   ├── Keuangan/
│   │   │   │   │   ├── Apbdes/
│   │   │   │   │   │   └── Index.vue
│   │   │   │   │   └── Laporan/
│   │   │   │   │       └── Index.vue
│   │   │   │   ├── Sosial/
│   │   │   │   │   ├── Program/
│   │   │   │   │   │   └── Index.vue
│   │   │   │   │   └── Penerima/
│   │   │   │   │       └── Index.vue
│   │   │   │   ├── Website/
│   │   │   │   │   ├── Artikel/
│   │   │   │   │   ├── Galeri/
│   │   │   │   │   └── Pengumuman/
│   │   │   │   ├── Lapak/
│   │   │   │   │   ├── Penjual/
│   │   │   │   │   └── Produk/
│   │   │   │   ├── Pengaduan/
│   │   │   │   │   └── Index.vue
│   │   │   │   └── Settings/
│   │   │   │       ├── User/
│   │   │   │       └── ApiKey/
│   │   │   │
│   │   │   ├── Web/
│   │   │   │   ├── Beranda.vue
│   │   │   │   ├── Artikel/
│   │   │   │   │   ├── Index.vue
│   │   │   │   │   └── Show.vue
│   │   │   │   ├── Galeri.vue
│   │   │   │   └── Lapak/
│   │   │   │       ├── Index.vue
│   │   │   │       └── Show.vue
│   │   │   │
│   │   │   ├── Warga/
│   │   │   │   ├── Login.vue
│   │   │   │   ├── Register.vue
│   │   │   │   ├── Dashboard.vue
│   │   │   │   ├── Surat/
│   │   │   │   │   ├── Index.vue     # riwayat surat
│   │   │   │   │   └── Ajukan.vue    # form permohonan baru
│   │   │   │   └── Pengaduan/
│   │   │   │       ├── Index.vue
│   │   │   │       └── Create.vue
│   │   │   │
│   │   │   └── Auth/
│   │   │       └── Login.vue         # login admin
│   │   │
│   │   ├── composables/
│   │   │   ├── useConfirm.ts         # dialog konfirmasi hapus
│   │   │   ├── useToast.ts           # notifikasi
│   │   │   └── useFilter.ts          # filter tabel (debounce, reset)
│   │   │
│   │   ├── stores/
│   │   │   └── auth.ts               # Pinia: user session
│   │   │
│   │   └── app.ts                    # entry point
│   │
│   ├── views/
│   │   └── app.blade.php             # satu-satunya Blade (Inertia root)
│   │
│   └── pdf/
│       └── surat.blade.php           # template PDF untuk DomPDF
│
├── routes/
│   ├── web.php
│   └── api.php
│
├── storage/
│   └── app/public/
│       ├── foto-penduduk/
│       ├── surat-pdf/
│       ├── lapak-produk/
│       ├── artikel-thumbnail/
│       └── galeri/
│
├── tests/
│   ├── Feature/
│   │   ├── Kependudukan/
│   │   │   └── PendudukTest.php
│   │   ├── Surat/
│   │   │   └── CetakSuratTest.php
│   │   └── Api/
│   │       ├── MobileAuthTest.php
│   │       └── KabupatenApiTest.php
│   └── Unit/
│       └── Services/
│           └── SuratServiceTest.php
│
├── .env
├── .env.example
├── composer.json
├── package.json
├── tsconfig.json
├── vite.config.ts
├── phpstan.neon
├── pint.json
└── pest.php
```
