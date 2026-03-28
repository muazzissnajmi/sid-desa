# STACK.md — Tech Stack & Packages

---

## Backend (PHP)

| Package | Versi | Fungsi |
|---|---|---|
| `laravel/framework` | ^11.0 | Framework utama |
| `laravel/sanctum` | ^4.0 | API token auth untuk mobile |
| `spatie/laravel-permission` | ^6.0 | Role & permission management |
| `barryvdh/laravel-dompdf` | ^3.0 | Generate PDF surat |
| `laravel/pint` | ^1.0 | Code style (built-in, dev) |
| `pestphp/pest` | ^3.0 | Testing framework |
| `larastan/larastan` | ^2.0 | Static analysis (dev) |

### Install command
```bash
composer require laravel/sanctum spatie/laravel-permission barryvdh/laravel-dompdf
composer require --dev laravel/pint pestphp/pest larastan/larastan
```

---

## Frontend (TypeScript + Vue)

| Package | Versi | Fungsi |
|---|---|---|
| `vue` | ^3.4 | Frontend framework |
| `@inertiajs/vue3` | ^2.0 | Inertia adapter Vue 3 |
| `typescript` | ^5.0 | TypeScript |
| `tailwindcss` | ^4.0 | CSS framework |
| `pinia` | ^2.0 | State management |
| `@vueuse/core` | ^11.0 | Utility composables |
| `@tiptap/vue-3` | ^2.0 | Rich text editor (template surat) |
| `vue-apexcharts` | ^1.0 | Grafik dashboard & statistik |
| `apexcharts` | ^3.0 | Core ApexCharts |

### shadcn-vue components (copy-paste, bukan install)
> Install via CLI: `npx shadcn-vue@latest add button input table dialog ...`

| Component | Dipakai di |
|---|---|
| Button | Seluruh app |
| Input, Select, Textarea | Semua form |
| Table | DataTable penduduk, surat, dll |
| Dialog / Modal | Konfirmasi hapus, form popup |
| Badge | Status penduduk, status surat |
| Card | Dashboard widgets |
| Tabs | Halaman detail penduduk |
| Toast | Notifikasi sukses/error |
| Pagination | Semua tabel |

### Dev dependencies
| Package | Fungsi |
|---|---|
| `vite` | Build tool (built-in Laravel) |
| `vue-tsc` | TypeScript check untuk Vue |
| `eslint` + `@vue/eslint-config-typescript` | Linting |
| `prettier` + `prettier-plugin-tailwindcss` | Formatting |

### Install command
```bash
npm install pinia @vueuse/core @tiptap/vue-3 @tiptap/starter-kit vue-apexcharts apexcharts
npm install -D vue-tsc eslint @vue/eslint-config-typescript prettier prettier-plugin-tailwindcss
```

---

## Starter Kit Laravel (saat init project)

```bash
laravel new sid-desa
# pilih: Vue dengan TypeScript, Inertia, Pest, tidak pakai dark mode
```

Ini akan otomatis setup:
- Inertia.js + Vue 3 + TypeScript
- Tailwind CSS
- Vite
- Auth pages (login, register, dll)

---

## Infrastructure per VPS

| Software | Versi | Config |
|---|---|---|
| Nginx | latest | Reverse proxy ke PHP-FPM |
| PHP-FPM | 8.3 | Process manager |
| MySQL | 8.0 | Database |
| Supervisor | latest | Jaga queue worker tetap hidup |
| Redis | 7.x | *(opsional)* Cache + queue driver lebih cepat |

### Nginx config (contoh)
```nginx
server {
    listen 80;
    server_name desa.domain.com;
    root /var/www/sid-desa/public;

    add_header X-Frame-Options "SAMEORIGIN";
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

### Supervisor config (queue worker)
```ini
[program:sid-desa-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/sid-desa/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
numprocs=1
```

---

## Environment Variables Penting

```env
APP_NAME="SID Desa [Nama Desa]"
APP_ENV=production
APP_KEY=           # generate: php artisan key:generate
APP_URL=https://desa.domain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=sid_desa
DB_USERNAME=
DB_PASSWORD=

QUEUE_CONNECTION=database   # atau redis kalau ada

FILESYSTEM_DISK=local       # atau s3

# Opsional
REDIS_HOST=127.0.0.1
```
