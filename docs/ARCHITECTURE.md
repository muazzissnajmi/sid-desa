# ARCHITECTURE.md — Keputusan Arsitektur

---

## Konteks

Project ini adalah sistem informasi desa (SID) yang dibangun dari scratch dengan Laravel 11, menggantikan OpenSID yang berbasis CodeIgniter 3 + Laravel hybrid. Dibangun untuk satu desa, dengan desain yang memungkinkan deployment di desa lain sebagai instance terpisah.

---

## Prinsip Desain

1. **1 desa = 1 VPS = 1 instalasi** — tidak ada multi-tenancy, setiap desa punya server sendiri
2. **API-first untuk konsumsi eksternal** — web admin pakai Inertia (bukan API), tapi mobile dan kabupaten pakai REST API
3. **TypeScript di seluruh frontend** — semua Vue component dan composable ditulis TypeScript
4. **Business logic di Service layer** — controller tetap tipis, logika kompleks di `app/Services/`

---

## Diagram Arsitektur

```
VPS Desa (1 server per desa)
┌──────────────────────────────────────────────────┐
│              Laravel 11 (PHP 8.3)                │
│                                                  │
│  ┌─────────────────┐  ┌──────────────────────┐  │
│  │   /admin        │  │   /api/v1/           │  │
│  │   Admin Panel   │  │                      │  │
│  │   (Inertia +    │  │  Mobile → Sanctum    │  │
│  │    Vue 3 TS)    │  │  Kabupaten → API Key │  │
│  └─────────────────┘  └──────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │   /   Website Publik (Inertia + Vue 3 TS)  │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │   /warga   Portal Mandiri (Inertia + Vue)  │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  MySQL                 Storage (lokal/S3)        │
└──────────────────────────────────────────────────┘
        ↑                  ↑               ↑
  Browser Admin      Flutter App     Dashboard Kab.
  (Perangkat Desa)  (Warga/Kades)   (Project Terpisah)
```

---

## Kenapa Laravel + Inertia (bukan Next.js atau NestJS)?

| Opsi | Alasan Tidak Dipilih |
|---|---|
| Laravel API + Next.js | Dua project, dua deployment — overhead untuk 1 developer |
| NestJS + Next.js | Full TypeScript tapi ekosistem Indonesia untuk SID masih kecil, tidak ada referensi |
| Laravel + Filament | Cocok tapi TypeScript tidak bisa masuk ke admin panel Filament |
| **Laravel + Inertia + Vue TS** | ✅ Satu project, satu deployment, TypeScript di frontend, Laravel matang untuk PDF/queue/auth |

---

## Routing Strategy

```
web.php
├── /                    → Web\BerandaController (website publik)
├── /artikel/*           → Web\ArtikelController
├── /galeri              → Web\GaleriController
├── /lapak/*             → Web\LapakController
├── /warga/*             → Warga\* (auth warga, portal mandiri)
└── /admin/*             → Admin\* (middleware: auth + role)

api.php
├── /api/v1/auth/*       → Api\V1\Mobile\AuthController (public)
├── /api/v1/*            → Api\V1\Mobile\* (middleware: sanctum)
└── /api/v1/kabupaten/*  → Api\V1\Kabupaten\* (middleware: api.key)
```

---

## Auth Flow

### Admin Web (session-based)
```
Login form → Laravel Auth → session cookie → Inertia SSR
```

### Warga Web (session-based, terpisah guard)
```
Login NIK+password → guard:warga → session → Inertia
```

### Mobile Flutter (token-based)
```
POST /api/v1/auth/login (NIK+password) → Sanctum token → simpan di secure storage
Header: Authorization: Bearer {token}
```

### Dashboard Kabupaten (API Key)
```
Header: X-API-Key: {key}
→ ApiKeyMiddleware → hash check → attach izin ke request
Endpoint read-only saja, tidak bisa mutasi data
```

---

## Service Layer Pattern

Controller hanya handle HTTP (validasi input, return response). Logic di Service.

```php
// Controller (tipis)
public function cetak(CetakSuratRequest $request): Response
{
    $surat = $this->suratService->terbitkan(
        penduduk: Penduduk::findOrFail($request->penduduk_id),
        template: SuratTemplate::findOrFail($request->template_id),
        keperluan: $request->keperluan,
    );
    return Inertia::render('Admin/Surat/Preview', ['surat' => $surat]);
}

// SuratService (logika)
public function terbitkan(Penduduk $penduduk, SuratTemplate $template, string $keperluan): SuratTerbit
{
    $nomor  = $this->generateNomor($template);
    $html   = $this->renderVariabel($template->konten_html, $penduduk);
    $pdf    = $this->generatePdf($html);
    return SuratTerbit::create([...]);
}
```

---

## TypeScript Strategy

Semua tipe model didefinisikan di `resources/js/types/models.ts` dan di-import ke seluruh codebase frontend.

```typescript
// types/models.ts
export interface Penduduk {
  id: number
  nik: string
  nama: string
  tempat_lahir: string
  tanggal_lahir: string
  jenis_kelamin: 'L' | 'P'
  agama: string
  pendidikan: string
  pekerjaan: string
  status_perkawinan: string
  wilayah_id: number
  keluarga_id: number | null
  foto: string | null
  status: 'aktif' | 'meninggal' | 'pindah'
}

export interface PageProps {
  auth: { user: User }
  flash: { success?: string; error?: string }
}
```

Inertia shared props di-augment lewat `types/inertia.d.ts` agar `usePage().props` fully typed.
