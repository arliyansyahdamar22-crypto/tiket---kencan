# Panduan Deploy "Tiket Kencan" (Django)

File-file berikut sudah disiapkan supaya project ini siap disebar ke hosting:

| File | Fungsi |
|---|---|
| `requirements.txt` | Daftar library yang perlu di-install hosting |
| `Procfile` | Perintah untuk menjalankan server (`gunicorn`) + migrasi otomatis |
| `runtime.txt` | Versi Python yang dipakai |
| `.gitignore` | Supaya file sampah (venv, db.sqlite3, dll) tidak ikut ter-upload |
| `core/settings.py` | Sudah disesuaikan: baca `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_URL` dari environment variable, plus whitenoise untuk static files |

---

## Langkah 1 — Push ke GitHub

```bash
cd tiket_kencan
git init
git add .
git commit -m "Website undangan kencan interaktif - siap deploy"
```

Buat repository baru di https://github.com/new, lalu:

```bash
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git branch -M main
git push -u origin main
```

---

## Langkah 2A — Deploy ke Railway (paling gampang)

1. Buka https://railway.app, login pakai akun GitHub.
2. Klik **New Project** → **Deploy from GitHub repo** → pilih repo tadi.
3. Railway otomatis mendeteksi `requirements.txt` dan `Procfile`, lalu build sendiri.
4. Masuk ke tab **Variables**, tambahkan environment variable:
   - `SECRET_KEY` → isi dengan string acak panjang (boleh generate di https://djecrety.ir)
   - `DEBUG` → `False`
   - `ALLOWED_HOSTS` → isi dengan domain yang Railway berikan, contoh: `tiket-kencan-production.up.railway.app`
5. Klik **Settings** → **Generate Domain** untuk dapat URL publik (`https://xxxx.up.railway.app`).
6. Tunggu proses deploy selesai (lihat tab **Deployments**), lalu buka URL-nya — bisa langsung diakses dari HP lewat Chrome.

---

## Langkah 2B — Deploy ke Render (alternatif, juga gratis)

1. Buka https://render.com, login pakai GitHub.
2. Klik **New** → **Web Service** → pilih repo tadi.
3. Isi konfigurasi:
   - **Build Command**: `pip install -r requirements.txt && python manage.py collectstatic --noinput`
   - **Start Command**: `gunicorn core.wsgi`
4. Di bagian **Environment Variables**, tambahkan:
   - `SECRET_KEY` → string acak
   - `DEBUG` → `False`
   - `ALLOWED_HOSTS` → domain yang Render berikan, misal `tiket-kencan.onrender.com`
5. Klik **Create Web Service**, tunggu build selesai.
6. URL yang diberikan (`https://tiket-kencan.onrender.com`) bisa langsung dibuka dari HP.

> Catatan Render (paket gratis): server akan "tidur" kalau tidak diakses ±15 menit, jadi akses pertama setelah lama tidak dibuka mungkin agak lambat (10-30 detik) sebelum server "bangun" lagi. Ini normal untuk paket gratis.

---

## Langkah 3 — Cek dari HP

Setelah deploy selesai dan status **Live/Deployed**:
1. Buka Chrome di HP.
2. Ketik URL yang diberikan Railway/Render di address bar.
3. Website akan tampil sama seperti di laptop, lengkap dengan alur amplop → ajakan → jadwal → tiket.

---

## Kalau mau testing cepat dulu sebelum deploy permanen (opsional)

Pakai ngrok seperti dibahas sebelumnya:
```bash
python manage.py runserver
ngrok http 8000
```
URL ngrok bisa dibuka dari HP, tapi sifatnya sementara (mati kalau laptop/ngrok ditutup) — cocok untuk cek cepat sebelum deploy beneran ke Railway/Render.

---

## Troubleshooting umum

- **Error "DisallowedHost"** → berarti domain hosting belum dimasukkan ke environment variable `ALLOWED_HOSTS`. Tambahkan domainnya (tanpa `https://`, cukup nama domainnya saja).
- **CSS/tampilan hilang di hosting (halaman polos tanpa style)** → pastikan `whitenoise` ada di `requirements.txt` dan build command menjalankan `collectstatic`.
- **Error 500 setelah deploy** → set sementara `DEBUG=True` di environment variable hosting untuk melihat detail errornya, lalu kembalikan ke `False` setelah masalah ketemu (jangan lupa dikembalikan, demi keamanan).
