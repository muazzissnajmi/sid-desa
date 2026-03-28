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

**Contoh controller yang benar:**
```php
// BENAR — controller tipis, delegasi ke Service
class CetakSuratController extends Controller
{
    public function store(CetakSuratRequest $request, SuratService $suratService): RedirectResponse
    {
        $surat = $suratService->terbitkan(
            penduduk: Penduduk::findOrFail($request->penduduk_id),
            template: SuratTemplate::findOrFail($request->template_id),
            keperluan: $request->keperluan,
        );
        return redirect()->route('admin.surat.arsip.show', $surat)->with('success', 'Surat berhasil diterbitkan.');
    }
}

// SALAH — logika bisnis di controller
class CetakSuratController extends Controller
{
    public function store(Request $request): RedirectResponse
    {
        $nomor = '470/' . date('Y') . '/' . SuratTerbit::count() + 1; // jangan begini
        $html  = str_replace('{{nama}}', $penduduk->nama, $template->konten_html);
        // ... 50 baris logika di controller
    }
}
```

**Contoh API Resource:**
```php
class PendudukResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'             => $this->id,
            'nik'            => $this->nik,
            'nama'           => $this->nama,
            'tanggal_lahir'  => $this->tanggal_lahir->format('Y-m-d'),
            'wilayah'        => $this->wilayah->nama_lengkap,
            'foto'           => $this->foto ? Storage::url($this->foto) : null,
        ];
    }
}
```

### TypeScript (Vue)
- Semua tipe model di `resources/js/types/models.ts` — import dari sana, jangan redefinisi
- Semua Vue page pakai `<script setup lang="ts">`
- Props ke Inertia page didefinisikan sebagai TypeScript interface
- Composables di `resources/js/composables/` — prefix `use`

**Contoh Vue page yang benar:**
```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useForm } from '@inertiajs/vue3'
import type { Penduduk, Wilayah } from '@/types/models'

// Props selalu didefinisikan dengan interface
interface Props {
  penduduk: Penduduk
  wilayah: Wilayah[]
}

const props = defineProps<Props>()

const form = useForm({
  nama: props.penduduk.nama,
  nik: props.penduduk.nik,
  wilayah_id: props.penduduk.wilayah_id,
})

const submit = () => form.put(route('admin.penduduk.update', props.penduduk.id))
</script>
```

**Contoh types/models.ts:**
```typescript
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
  status: 'aktif' | 'meninggal' | 'pindah'
  foto: string | null
  wilayah_id: number
  wilayah?: Wilayah
  keluarga?: Keluarga
}

export interface PageProps extends Record<string, unknown> {
  auth: { user: User }
  flash: { success?: string; error?: string }
}
```

### Database
- Nama tabel: snake_case bahasa Indonesia (`surat_terbit`, bukan `issued_letters`)
- Semua tabel punya `timestamps()`
- Soft delete hanya untuk: `penduduk`, `keluarga`, `surat_terbit`
- Lihat `docs/DATABASE.md` untuk schema lengkap

## Git Workflow

**Branch strategy:**
```
main    → stable, hanya merge dari dev setelah fitur selesai + tested
dev     → development aktif sehari-hari
feat/*  → fitur besar (contoh: feat/modul-surat)
fix/*   → bugfix
```

**Commit message format:** `<type>(<scope>): <pesan>`
- `feat(penduduk): tambah CRUD data penduduk`
- `fix(surat): perbaiki generate nomor duplikat`
- `chore(db): tambah migration tabel kelompok`

**Remote repo:** Saat repo sudah dibuat, jalankan:
```bash
git remote add origin <url-repo>
git push -u origin main
git push -u origin dev
```

Gunakan `/commit` untuk commit dengan pesan otomatis.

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
