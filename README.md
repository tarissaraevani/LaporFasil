# LaporFasil

Aplikasi web berbasis Django untuk melaporkan kerusakan atau masalah fasilitas kampus,
memantau proses penanganannya, dan membantu staf menentukan prioritas perbaikan.

🔗 **Demo langsung:** https://laporfasil-mml930tmb-lapor-fasil.vercel.app/

## Fitur utama

- Pendaftaran dan login akun pengguna.
- Membuat laporan dengan judul, deskripsi, foto, kategori, tingkat urgensi, lantai,
  lokasi, dan pin lokasi pada denah lantai.
- Lokasi dan kategori dapat diketik secara manual. Lokasi baru akan dibuat otomatis
  jika belum tersedia.
- Peringatan laporan duplikat berdasarkan lokasi dan kategori sebelum laporan dikirim.
- Dukungan **Saya juga mengalami masalah** dan daftar laporan yang didukung pengguna.
- Alur status laporan:
  **Dilaporkan -> Diverifikasi -> Dikerjakan -> Selesai**, lengkap dengan riwayat status,
  catatan, petugas, dan foto bukti.
- Skor prioritas otomatis berdasarkan urgensi, jumlah dukungan, lama menunggu,
  kategori aksesibilitas, serta isu kebersihan dan keamanan dengan urgensi tinggi.
- Dashboard staf dengan pencarian, filter status/kategori/urgensi, daftar prioritas,
  statistik, rata-rata waktu penyelesaian, rating, galeri hasil perbaikan, dan denah laporan.
- Staf dapat mengubah status, menetapkan target selesai, mengunggah foto hasil
  perbaikan, dan menambahkan catatan tindakan.
- Pelapor dapat mengubah atau membatalkan laporan selama status masih **Dilaporkan**.
- Pelapor dapat memberi komentar dan rating 1-5 bintang setelah laporan selesai.
- Notifikasi pembaruan status pada pengguna, serta notifikasi laporan baru pada staf.
- Pengumuman kampus yang dapat dikelola staf.
- Ekspor laporan staf ke CSV atau Excel (XLSX) dengan filter periode dan status.
- QR untuk lokasi dan lantai tertentu. Memindai QR membuka formulir laporan dengan
  lokasi/lantai yang telah terisi.
- Manifest PWA dan service worker untuk ikon, pemasangan aplikasi, dan dukungan
  notification/push pada browser yang mendukung.

## Teknologi

- Python dan Django
- SQLite untuk pengembangan lokal
- PostgreSQL Neon melalui `DATABASE_URL`
- Pillow dan qrcode untuk foto serta pembuatan QR
- openpyxl untuk ekspor Excel
- WhiteNoise untuk penyajian file statis
- Gunicorn untuk mode produksi

## Persiapan dan menjalankan aplikasi

### Prasyarat

- Python 3.10 atau lebih baru direkomendasikan
- PowerShell atau terminal dengan Python aktif
- Untuk database Neon: akses ke Neon dan variabel `DATABASE_URL`

### Windows (PowerShell)

```powershell
py -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe manage.py migrate
.venv\Scripts\python.exe manage.py seed
.venv\Scripts\python.exe manage.py runserver
```

### macOS / Linux

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py seed
python manage.py runserver
```

Buka `http://127.0.0.1:8000/`.

Di Windows, `run.bat` dapat digunakan untuk menjalankan server setelah virtual
environment `.venv` dan dependensi sudah tersedia. `run.bat` tidak membuat
virtual environment, tidak menginstal package, dan tidak menjalankan migrasi.
Skrip tersebut membuka `http://127.0.0.1:8000` lalu menjalankan server pada
`127.0.0.1:8000`.

## Data demo dan akun

Perintah berikut mengisi lokasi, pengumuman, dan laporan contoh:

```powershell
.venv\Scripts\python.exe manage.py seed
```

Akun demo yang dibuat atau dipakai oleh perintah `seed`:

| Peran | Username | Password | Akses |
|---|---|---|---|
| Staf | `staf` | `staf12345` | Dashboard staf, ubah status, unggah bukti, kelola pengumuman, cetak QR, ekspor |
| Pengguna/Mahasiswa | `rani` | `rani12345` | Buat, dukung, komentari, edit, batalkan, dan nilai laporan |

Perintah `seed` tidak membuat akun Django administrator. Untuk membuat akun admin
yang dapat masuk ke `/admin/`, jalankan:

```powershell
.venv\Scripts\python.exe manage.py createsuperuser
```

Pada Django dengan akun staff biasa dan superuser, `/admin/` hanya tersedia bagi
pengguna dengan hak Django yang sesuai.

## Konfigurasi database

Tanpa `DATABASE_URL`, aplikasi menggunakan `db.sqlite3` di folder proyek.

Untuk Neon, buat file `.env` di folder proyek:

```dotenv
DATABASE_URL=postgresql://...
DATABASE_URL_UNPOOLED=postgresql://...
```

Nilai `DATABASE_URL` yang pooled digunakan untuk lalu lintas aplikasi.
`DATABASE_URL_UNPOOLED` dapat digunakan untuk koneksi langsung saat migrasi atau
operasi database yang membutuhkan koneksi tanpa pooling.

Konfigurasi yang tersedia di `config/settings.py`:

| Variabel | Default | Fungsi |
|---|---|---|
| `DATABASE_URL` | kosong | Menggunakan PostgreSQL Neon/URL database lain |
| `SECRET_KEY` | nilai development | Secret key Django; wajib diganti di produksi |
| `DEBUG` | `1` | Aktifkan mode debug saat bernilai `1` |
| `ALLOWED_HOSTS` | `*` | Daftar host yang dipisahkan koma |
| `CSRF_TRUSTED_ORIGINS` | kosong | Daftar origin CSRF tepercaya yang dipisahkan koma |
| `SECURE_SSL_REDIRECT` | `1` | Redirect HTTPS saat production/debug dinonaktifkan |

Jangan commit `.env`, kredensial database, atau `SECRET_KEY` produksi.

## Perintah bermanfaat

```powershell
# Terapkan seluruh migrasi
.venv\Scripts\python.exe manage.py migrate

# Buat akun administrator Django
.venv\Scripts\python.exe manage.py createsuperuser

# Isi lokasi dan data contoh
.venv\Scripts\python.exe manage.py seed

# Tampilkan ringkasan statistik laporan
.venv\Scripts\python.exe manage.py ringkasan_laporan

# Ringkasan berdasarkan kategori
.venv\Scripts\python.exe manage.py ringkasan_laporan --kategori ac

# Jalankan tes
.venv\Scripts\python.exe manage.py test

# Siapkan file statis untuk deployment
.venv\Scripts\python.exe manage.py collectstatic --noinput
```

Mode produksi dapat dijalankan melalui Gunicorn setelah variabel produksi disetel:

```sh
gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

## Tes

Windows:

```powershell
.venv\Scripts\python.exe manage.py test
```

macOS/Linux:

```sh
python manage.py test
```

## Struktur proyek

- `config/` — pengaturan Django, routing tingkat proyek, dan WSGI
- `laporan/` — aplikasi utama
- `laporan/models.py` — lokasi, laporan, riwayat status, komentar, dan pengumuman
- `laporan/forms.py` — validasi formulir, ukuran foto, lokasi, kategori, dan rating
- `laporan/services.py` — skor prioritas, pencarian duplikat, dan pencatatan status
- `laporan/views.py` — halaman, dashboard staf, ekspor, QR, notifikasi, dan PWA
- `laporan/urls.py` — route URL aplikasi
- `laporan/management/commands/` — perintah `seed` dan `ringkasan_laporan`
- `laporan/migrations/` — riwayat skema database
- `templates/` — template HTML responsif
- `media/laporan/` — foto kerusakan yang diunggah
- `media/perbaikan/` — foto hasil perbaikan yang diunggah
