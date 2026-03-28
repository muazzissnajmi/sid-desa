# PROGRESS.md — SID Desa Development Tracker

> File ini adalah master tracker. Update setiap kali ada progress.
> Format status: `[ ]` belum · `[~]` sedang · `[x]` selesai

---

## Status Saat Ini

**Phase aktif:** Fase 0 — Setup
**Terakhir update:** 2026-03-29
**Branch aktif:** -

---

## Fase 0 — Setup & Fondasi
- [ ] Buat project Laravel 11 baru (`laravel new sid-desa`)
- [ ] Install starter kit Inertia + Vue 3 + TypeScript
- [ ] Install packages:
  - [ ] `laravel/sanctum`
  - [ ] `spatie/laravel-permission`
  - [ ] `barryvdh/laravel-dompdf`
  - [ ] `tiptap-php/tiptap-converter` (untuk surat)
- [ ] Setup Tailwind CSS v4 + shadcn-vue
- [ ] Konfigurasi `tsconfig.json` dan `vite.config.ts`
- [ ] Buat layout dasar:
  - [ ] `AdminLayout.vue`
  - [ ] `WebLayout.vue`
  - [ ] `WargaLayout.vue`
- [ ] Setup role/permission awal (admin, operator, kepala_desa, warga)
- [ ] Halaman login admin
- [ ] Seeder: user admin default
- [ ] Setup routes dasar (`web.php`, `api.php`)

---

## Fase 1 — Kependudukan
- [ ] **Wilayah** (Dusun → RW → RT)
  - [ ] Migration + Model
  - [ ] CRUD controller + routes
  - [ ] Vue pages: Index, Create, Edit
- [ ] **Penduduk**
  - [ ] Migration + Model (NIK, biodata lengkap, foto, status)
  - [ ] CRUD controller + routes
  - [ ] Vue pages: Index (tabel + filter + search), Create, Edit, Show
  - [ ] Upload foto KTP
- [ ] **Keluarga (KK)**
  - [ ] Migration + Model
  - [ ] CRUD + relasi anggota
  - [ ] Vue pages + manajemen anggota keluarga
- [ ] **Mutasi Penduduk**
  - [ ] Migration + Model (lahir, meninggal, pindah masuk/keluar)
  - [ ] Controller + form mutasi
  - [ ] Update status penduduk otomatis
- [ ] **Kelompok & Lembaga**
  - [ ] Migration + Model
  - [ ] CRUD + manajemen anggota

---

## Fase 2 — Surat Menyurat
- [ ] **Template Surat**
  - [ ] Migration + Model (`konten_html`, `variabel_json`)
  - [ ] CRUD dengan TipTap editor
  - [ ] Sistem variabel: `{{nama}}`, `{{nik}}`, `{{alamat}}`, dll
- [ ] **Cetak Surat**
  - [ ] `SuratService`: render variabel → HTML → DomPDF
  - [ ] Generate nomor surat otomatis
  - [ ] Simpan PDF ke storage
- [ ] **Arsip Surat**
  - [ ] Tabel riwayat surat terbit
  - [ ] Download ulang PDF
  - [ ] Filter per penduduk / tanggal / jenis

---

## Fase 3 — Dashboard & Statistik
- [ ] **Dashboard Admin**
  - [ ] Widget: total penduduk, KK, surat bulan ini, pengaduan baru
  - [ ] Grafik penduduk per bulan (ApexCharts)
- [ ] **Statistik Penduduk**
  - [ ] Grafik per: agama, pendidikan, pekerjaan, usia, jenis kelamin
  - [ ] `StatistikService` untuk agregasi data
  - [ ] Export data statistik (PDF / Excel)

---

## Fase 4 — Keuangan & Sosial
- [ ] **APBDes**
  - [ ] Migration + Model (pendapatan, belanja, pembiayaan)
  - [ ] CRUD per tahun anggaran
  - [ ] Laporan realisasi vs anggaran
- [ ] **Program Bantuan**
  - [ ] Migration + Model program (PKH, BPNT, dll)
  - [ ] CRUD penerima bantuan
  - [ ] Filter + export daftar penerima

---

## Fase 5 — Website Publik Desa
- [ ] **Artikel / Berita**
  - [ ] Migration + Model (judul, slug, konten, thumbnail, status)
  - [ ] CRUD di admin
  - [ ] Halaman publik: list + detail artikel
- [ ] **Galeri Foto**
  - [ ] Migration + Model
  - [ ] Upload + urutan foto
  - [ ] Halaman publik galeri
- [ ] **Pengumuman**
  - [ ] Migration + Model (tanggal mulai/selesai, prioritas)
  - [ ] Tampil di website publik
- [ ] Layout website publik desa (header, footer, navigasi)

---

## Fase 6 — Portal Warga & API
- [ ] **Auth Warga**
  - [ ] Login dengan NIK + password
  - [ ] Register warga (verifikasi NIK di data penduduk)
- [ ] **Permohonan Surat Online**
  - [ ] Form permohonan → pilih jenis surat → isi keperluan
  - [ ] Tracking status: diterima → diproses → selesai
  - [ ] Notif status via halaman/portal
- [ ] **Pengaduan Warga**
  - [ ] Form pengaduan (nama, subjek, isi, foto)
  - [ ] Admin bisa balas pengaduan
- [ ] **API Mobile (Sanctum)**
  - [ ] `POST /api/v1/auth/login`
  - [ ] `GET /api/v1/profil`
  - [ ] `GET /api/v1/surat`
  - [ ] `POST /api/v1/surat/permohonan`
  - [ ] `GET /api/v1/pengumuman`
  - [ ] `POST /api/v1/pengaduan`
  - [ ] `GET /api/v1/lapak/produk`
- [ ] **API Kabupaten (API Key)**
  - [ ] Middleware `ApiKeyMiddleware`
  - [ ] `GET /api/v1/kabupaten/statistik/penduduk`
  - [ ] `GET /api/v1/kabupaten/statistik/keuangan/{tahun}`
  - [ ] `GET /api/v1/kabupaten/statistik/bantuan`
  - [ ] Generate & manajemen API key di admin

---

## Fase 7 — Lapak
- [ ] **Manajemen Penjual**
  - [ ] Registrasi toko oleh warga
  - [ ] Verifikasi penjual oleh admin
- [ ] **Produk**
  - [ ] CRUD produk + foto + kategori
  - [ ] Stok management
- [ ] **Halaman Publik Lapak**
  - [ ] Browse produk, filter kategori
  - [ ] Detail produk + kontak penjual
- [ ] **API Lapak** untuk mobile

---

## Catatan & Keputusan

| Tanggal | Catatan |
|---|---|
| 2026-03-29 | Arsitektur final diputuskan: Laravel 11 + Inertia + Vue 3 TS |
| 2026-03-29 | 1 desa = 1 VPS = 1 instalasi (tidak pakai multi-tenancy) |
| 2026-03-29 | Mobile app: Flutter (dibuat terpisah, konsumsi REST API) |
| 2026-03-29 | Dashboard kabupaten: project terpisah, dibuat setelah sistem desa selesai |
