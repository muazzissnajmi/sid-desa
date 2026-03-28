# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tentang Project

SID Desa — Sistem Informasi Desa built from scratch dengan Laravel 11 + Inertia.js + Vue 3 TypeScript. Menggantikan OpenSID (CodeIgniter 3) untuk kebutuhan satu desa dengan arsitektur yang lebih modern.

**Nama desa:** Gampong Geulanggang Gampong
**Kecamatan:** Kota Juang
**Kabupaten:** Bireuen
**Deployment model:** 1 desa = 1 VPS = 1 instalasi (bukan multi-tenant)

## Commands

```bash
# Install dependencies
composer install
npm install

# Development
php artisan serve
npm run dev              # Vite HMR

# Build production
npm run build

# Database
php artisan migrate
php artisan db:seed

# Testing
./vendor/bin/pest                   # semua test
./vendor/bin/pest tests/Feature/Surat  # test spesifik folder
./vendor/bin/pest --filter=CetakSurat  # test spesifik nama

# Code quality
./vendor/bin/pint                   # PHP code style
./vendor/bin/phpstan analyse        # static analysis
npm run type-check                  # TypeScript check (vue-tsc)
npm run lint                        # ESLint
```

## Arsitektur

Lihat `docs/ARCHITECTURE.md` untuk diagram lengkap.

**Tiga interface dalam satu project:**
- `/admin/*` → admin panel perangkat desa (Inertia + Vue 3 TS)
- `/` dan `/artikel`, `/galeri`, `/lapak` → website publik desa
- `/warga/*` → portal mandiri warga (login dengan NIK)

**Dua API layer:**
- `/api/v1/*` → mobile Flutter, auth via Sanctum token
- `/api/v1/kabupaten/*` → dashboard kabupaten (project terpisah), auth via `X-API-Key` header

## Konvensi Kode

### PHP (Laravel)
- Controller tetap tipis — logika bisnis di `app/Services/`
- Gunakan Form Request untuk validasi (`app/Http/Requests/`)
- Gunakan API Resource untuk JSON response (`app/Http/Resources/`)
- Nama controller: `PendudukController`, bukan `PendudukManagementController`

### TypeScript (Vue)
- Semua tipe model di `resources/js/types/models.ts` — import dari sana, jangan redefinisi
- Semua Vue page pakai `<script setup lang="ts">`
- Props ke Inertia page didefinisikan sebagai TypeScript interface
- Composables di `resources/js/composables/` — prefix `use`

### Database
- Nama tabel: snake_case bahasa Indonesia (`surat_terbit`, bukan `issued_letters`)
- Semua tabel punya `timestamps()`
- Soft delete hanya untuk: `penduduk`, `keluarga`, `surat_terbit`
- Lihat `docs/DATABASE.md` untuk schema lengkap

## Workflow Otomatis

Ikuti alur ini di **setiap sesi** tanpa perlu diminta:

### Awal Sesi
1. Baca `PROGRESS.md` — identifikasi fase aktif dan task terakhir yang dikerjakan
2. Baca file `docs/` yang relevan dengan task yang akan dikerjakan

### Setiap Task Selesai
1. Update `PROGRESS.md` — tandai task dari `[ ]` atau `[~]` menjadi `[x]`
2. Jika task sedang berjalan (belum selesai) — tandai `[~]`
3. Jika ada keputusan penting (perubahan desain, pilihan library, solusi bug kritis) — tambahkan ke tabel **Catatan & Keputusan** di `PROGRESS.md` dengan tanggal hari ini

### Saat Ada Perubahan Teknis
| Jenis perubahan | Update file |
|---|---|
| Keputusan arsitektur baru | `docs/ARCHITECTURE.md` |
| Perubahan/tambah tabel DB | `docs/DATABASE.md` |
| Perubahan/tambah endpoint API | `docs/API.md` |
| Tambah package baru | `docs/STACK.md` |
| Tambah folder/file baru signifikan | `docs/FOLDER_STRUCTURE.md` |

### Akhir Sesi
Jika ada keputusan non-obvious yang perlu diingat lintas sesi, simpan ke memory:
`/root/.claude/projects/-www-wwwroot-gg-sigamcaroeng-com/memory/`

---

## Referensi Dokumen

| File | Isi |
|---|---|
| `PROGRESS.md` | Status development per fase — update setiap ada progress |
| `docs/ARCHITECTURE.md` | Keputusan arsitektur + diagram + rationale |
| `docs/DATABASE.md` | Schema lengkap semua tabel |
| `docs/API.md` | Kontrak REST API (mobile + kabupaten) |
| `docs/FOLDER_STRUCTURE.md` | Struktur folder lengkap |
| `docs/STACK.md` | Tech stack + versi + install commands |
