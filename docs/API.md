# API.md — Kontrak REST API

> Base URL: `https://desa.domain.com/api/v1`
> Semua response JSON dengan format standar di bawah.

---

## Format Response Standar

### Sukses
```json
{
  "success": true,
  "data": { ... },
  "message": "Berhasil"
}
```

### Sukses dengan pagination
```json
{
  "success": true,
  "data": [ ... ],
  "meta": {
    "current_page": 1,
    "last_page": 5,
    "per_page": 15,
    "total": 73
  }
}
```

### Error
```json
{
  "success": false,
  "message": "Pesan error",
  "errors": { "field": ["Pesan validasi"] }
}
```

---

## Mobile API (Sanctum Token)

### Auth

#### Login
```
POST /auth/login

Body:
{
  "nik": "3201234567890001",
  "password": "password123"
}

Response 200:
{
  "success": true,
  "data": {
    "token": "1|abc123...",
    "penduduk": {
      "id": 1,
      "nik": "3201234567890001",
      "nama": "Budi Santoso",
      "foto": "https://..."
    }
  }
}
```

#### Logout
```
POST /auth/logout
Header: Authorization: Bearer {token}
```

---

### Profil Warga

#### Get profil sendiri
```
GET /profil
Header: Authorization: Bearer {token}

Response 200:
{
  "success": true,
  "data": {
    "id": 1,
    "nik": "3201234567890001",
    "nama": "Budi Santoso",
    "tempat_lahir": "Bandung",
    "tanggal_lahir": "1990-05-15",
    "jenis_kelamin": "L",
    "agama": "Islam",
    "pendidikan": "S1",
    "pekerjaan": "Wiraswasta",
    "alamat": "Kp. Cisitu RT 001 RW 002",
    "wilayah": "RT 001 / RW 002 / Dusun Cisitu",
    "keluarga": {
      "no_kk": "3201234567890001",
      "kepala_keluarga": "Budi Santoso"
    },
    "foto": "https://..."
  }
}
```

---

### Surat

#### Riwayat surat warga sendiri
```
GET /surat
Header: Authorization: Bearer {token}

Response 200:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "nomor_surat": "470/SKD/001/2026",
      "jenis": "Surat Keterangan Domisili",
      "keperluan": "Melamar kerja",
      "tanggal_terbit": "2026-03-15",
      "status": "terbit",
      "file_pdf": "https://..."
    }
  ]
}
```

#### Ajukan permohonan surat baru
```
POST /surat/permohonan
Header: Authorization: Bearer {token}

Body:
{
  "template_id": 1,
  "keperluan": "Keperluan melamar kerja"
}

Response 201:
{
  "success": true,
  "data": {
    "id": 5,
    "status": "menunggu",
    "jenis": "Surat Keterangan Domisili",
    "keperluan": "Keperluan melamar kerja"
  },
  "message": "Permohonan surat berhasil diajukan"
}
```

#### Cek status permohonan
```
GET /surat/permohonan/{id}
Header: Authorization: Bearer {token}

Response 200:
{
  "success": true,
  "data": {
    "id": 5,
    "status": "selesai",
    "jenis": "Surat Keterangan Domisili",
    "keperluan": "Keperluan melamar kerja",
    "surat": {
      "nomor_surat": "470/SKD/002/2026",
      "file_pdf": "https://..."
    }
  }
}
```

---

### Pengumuman

```
GET /pengumuman?page=1

Response 200:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "judul": "Jadwal Posyandu Bulan April",
      "isi": "...",
      "penting": false,
      "tanggal_mulai": "2026-04-01",
      "tanggal_selesai": "2026-04-30"
    }
  ],
  "meta": { ... }
}
```

---

### Pengaduan

#### Kirim pengaduan
```
POST /pengaduan
Header: Authorization: Bearer {token}
Content-Type: multipart/form-data

Body:
{
  "subjek": "Jalan rusak di RT 002",
  "isi": "Jalan di depan balai desa sudah rusak parah...",
  "foto": [file] (opsional)
}

Response 201:
{
  "success": true,
  "data": { "id": 3, "status": "baru" },
  "message": "Pengaduan berhasil dikirim"
}
```

#### Riwayat pengaduan
```
GET /pengaduan
Header: Authorization: Bearer {token}
```

---

### Lapak

#### List produk
```
GET /lapak/produk?kategori_id=1&page=1&q=beras

Response 200:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "nama": "Beras Organik 5kg",
      "harga": 75000,
      "stok": 50,
      "foto": "https://...",
      "kategori": "Sembako",
      "penjual": {
        "nama_toko": "Toko Bu Sari",
        "kontak": "08123456789"
      }
    }
  ],
  "meta": { ... }
}
```

#### Detail produk
```
GET /lapak/produk/{id}
```

---

## Kabupaten API (API Key)

> Header wajib: `X-API-Key: {api_key}`
> Semua endpoint READ-ONLY

### Statistik Penduduk
```
GET /kabupaten/statistik/penduduk

Response 200:
{
  "success": true,
  "data": {
    "total": 3245,
    "laki_laki": 1623,
    "perempuan": 1622,
    "per_agama": { "Islam": 3100, "Kristen": 100, ... },
    "per_pendidikan": { "SD": 800, "SMP": 600, "SMA": 900, ... },
    "per_usia": {
      "0-5": 120,
      "6-17": 450,
      "18-60": 2200,
      "60+": 475
    },
    "per_wilayah": [
      { "nama": "Dusun Cisitu", "total": 850 },
      ...
    ]
  }
}
```

### Statistik Keuangan
```
GET /kabupaten/statistik/keuangan/{tahun}

Response 200:
{
  "success": true,
  "data": {
    "tahun": 2026,
    "pendapatan": { "anggaran": 500000000, "realisasi": 320000000 },
    "belanja": { "anggaran": 480000000, "realisasi": 290000000 },
    "pembiayaan": { "anggaran": 20000000, "realisasi": 10000000 }
  }
}
```

### Statistik Bantuan
```
GET /kabupaten/statistik/bantuan

Response 200:
{
  "success": true,
  "data": [
    {
      "program": "PKH",
      "total_penerima": 124,
      "periode": "2026-01-01 s/d 2026-12-31"
    },
    {
      "program": "BPNT",
      "total_penerima": 210,
      "periode": "2026-01-01 s/d 2026-12-31"
    }
  ]
}
```

### Ringkasan Surat
```
GET /kabupaten/surat/ringkasan?tahun=2026

Response 200:
{
  "success": true,
  "data": {
    "total_terbit": 520,
    "per_bulan": [45, 60, 38, ...],
    "per_jenis": {
      "Surat Keterangan Domisili": 180,
      "Surat Keterangan Tidak Mampu": 95,
      ...
    }
  }
}
```

---

## HTTP Status Codes

| Code | Kapan |
|---|---|
| 200 | Sukses GET / aksi lain |
| 201 | Sukses POST (create) |
| 422 | Validasi gagal |
| 401 | Tidak ada / token invalid |
| 403 | Tidak punya izin |
| 404 | Data tidak ditemukan |
| 500 | Server error |
