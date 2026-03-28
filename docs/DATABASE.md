# DATABASE.md — Schema & Relasi

---

## Diagram Relasi (ringkas)

```
wilayah (self-referential: dusun → rw → rt)
    ↑
keluarga ──── keluarga_anggota ──── penduduk
                                       │
                              mutasi_penduduk
                                       │
                              kelompok_anggota ──── kelompok
                                       │
                              penerima_bantuan ──── program_bantuan
                                       │
                              permohonan_surat ──── surat_terbit ──── surat_template
                                       │
                              lapak_penjual ──── lapak_produk ──── lapak_kategori
```

---

## Tabel per Modul

### Wilayah

```sql
wilayah
- id
- nama          string
- jenis         enum('dusun','rw','rt')
- parent_id     FK → wilayah.id (null untuk dusun)
- urutan        int
- timestamps
```

---

### Kependudukan

```sql
penduduk
- id
- nik           string(16) unique
- nama          string
- tempat_lahir  string
- tanggal_lahir date
- jenis_kelamin enum('L','P')
- agama         enum('Islam','Kristen','Katolik','Hindu','Buddha','Konghucu')
- pendidikan    enum('Tidak Sekolah','SD','SMP','SMA','D1','D2','D3','S1','S2','S3')
- pekerjaan     string
- status_perkawinan enum('Belum Kawin','Kawin','Cerai Hidup','Cerai Mati')
- kewarganegaraan enum('WNI','WNA')
- keluarga_id   FK → keluarga.id (nullable)
- wilayah_id    FK → wilayah.id
- alamat        text
- foto          string (path)
- status        enum('aktif','meninggal','pindah') default 'aktif'
- password      string nullable (untuk login portal warga)
- timestamps

keluarga
- id
- no_kk             string(16) unique
- kepala_keluarga_id FK → penduduk.id
- wilayah_id        FK → wilayah.id
- alamat            text
- timestamps

keluarga_anggota
- id
- keluarga_id   FK → keluarga.id
- penduduk_id   FK → penduduk.id
- hubungan      enum('Kepala Keluarga','Istri','Anak','Menantu','Cucu','Orang Tua','Mertua','Famili Lain','Pembantu','Lainnya')
- timestamps

mutasi_penduduk
- id
- penduduk_id   FK → penduduk.id
- jenis         enum('lahir','meninggal','pindah_masuk','pindah_keluar')
- tanggal       date
- keterangan    text nullable
- dokumen       string nullable (path file)
- created_by    FK → users.id
- timestamps

kelompok
- id
- nama          string
- jenis         string (PKK, Karang Taruna, Posyandu, dll — bebas)
- deskripsi     text nullable
- timestamps

kelompok_anggota
- id
- kelompok_id   FK → kelompok.id
- penduduk_id   FK → penduduk.id
- jabatan       string nullable
- timestamps
```

---

### Surat Menyurat

```sql
surat_template
- id
- kode          string unique (contoh: SKD, SKK, SKTM)
- nama          string (contoh: Surat Keterangan Domisili)
- kategori      string
- konten_html   longtext (HTML dengan variabel {{nama}}, {{nik}}, dll)
- variabel_json json (list variabel yang tersedia di template ini)
- aktif         boolean default true
- timestamps

-- Contoh variabel_json:
-- ["nama", "nik", "tempat_lahir", "tanggal_lahir", "alamat", "keperluan", "tanggal_surat", "nomor_surat"]

surat_terbit
- id
- nomor_surat   string unique (format: 470/SKD/001/2026)
- penduduk_id   FK → penduduk.id
- template_id   FK → surat_template.id
- keperluan     text
- tanggal_terbit date
- expired_at    date nullable
- file_pdf      string (path ke storage)
- status        enum('draft','terbit','batal') default 'terbit'
- catatan       text nullable
- dibuat_oleh   FK → users.id
- timestamps
```

---

### Keuangan

```sql
apbdes
- id
- tahun         year
- jenis         enum('pendapatan','belanja','pembiayaan')
- bidang        string nullable
- kegiatan      string nullable
- uraian        string
- anggaran      decimal(15,2)
- realisasi     decimal(15,2) default 0
- timestamps
```

---

### Sosial

```sql
program_bantuan
- id
- nama          string (PKH, BPNT, BLT, dll)
- jenis         string
- sumber_dana   string nullable
- periode_mulai date
- periode_selesai date nullable
- keterangan    text nullable
- timestamps

penerima_bantuan
- id
- program_id    FK → program_bantuan.id
- penduduk_id   FK → penduduk.id
- nominal       decimal(12,2) nullable
- status        enum('aktif','tidak_aktif')
- keterangan    text nullable
- timestamps
```

---

### Website

```sql
artikel
- id
- judul         string
- slug          string unique
- konten        longtext
- kategori      string
- thumbnail     string nullable
- status        enum('draft','publish') default 'draft'
- published_at  timestamp nullable
- created_by    FK → users.id
- timestamps

galeri
- id
- judul         string
- foto          string (path)
- keterangan    text nullable
- urutan        int default 0
- timestamps

pengumuman
- id
- judul         string
- isi           text
- penting       boolean default false
- tanggal_mulai date
- tanggal_selesai date nullable
- timestamps
```

---

### Pengaduan

```sql
pengaduan
- id
- penduduk_id   FK → penduduk.id (nullable, bisa anonim)
- nama          string (isi manual jika anonim)
- nik           string nullable
- subjek        string
- isi           text
- foto          string nullable
- status        enum('baru','diproses','selesai') default 'baru'
- respon        text nullable
- respon_oleh   FK → users.id (nullable)
- respon_at     timestamp nullable
- timestamps
```

---

### Portal Mandiri

```sql
permohonan_surat
- id
- penduduk_id   FK → penduduk.id
- template_id   FK → surat_template.id
- keperluan     text
- status        enum('menunggu','diproses','selesai','ditolak') default 'menunggu'
- catatan       text nullable (catatan penolakan / info tambahan)
- surat_id      FK → surat_terbit.id (null sampai diproses)
- timestamps
```

---

### Lapak

```sql
lapak_kategori
- id
- nama          string
- icon          string nullable
- timestamps

lapak_penjual
- id
- penduduk_id   FK → penduduk.id
- nama_toko     string
- deskripsi     text nullable
- foto          string nullable
- kontak        string nullable (WA / telepon)
- status_verifikasi enum('menunggu','terverifikasi','ditolak') default 'menunggu'
- timestamps

lapak_produk
- id
- penjual_id    FK → lapak_penjual.id
- kategori_id   FK → lapak_kategori.id
- nama          string
- deskripsi     text nullable
- harga         decimal(12,2)
- stok          int default 0
- foto          string nullable
- status        enum('aktif','nonaktif') default 'aktif'
- timestamps
```

---

### Users & API Keys

```sql
users
- id
- name          string
- email         string unique
- password      string
- timestamps

-- spatie/laravel-permission menambah:
-- model_has_roles, model_has_permissions, roles, permissions

api_keys
- id
- nama          string (misal: "Dashboard Kab. Bandung")
- key_hash      string unique (hash dari API key asli)
- izin_json     json (scope endpoint yang boleh diakses)
- aktif         boolean default true
- last_used_at  timestamp nullable
- timestamps
```

---

## Konvensi

- Semua tabel pakai `id` auto-increment
- Semua tabel pakai `created_at` dan `updated_at` (timestamps)
- Soft delete (`deleted_at`) hanya untuk: `penduduk`, `keluarga`, `surat_terbit`
- Foreign key constraint aktif di production
- Nama kolom: snake_case bahasa Indonesia
