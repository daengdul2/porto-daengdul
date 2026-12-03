# Portofolio Daengdul

Landing page portofolio pribadi untuk **Daengdul — editor foto & video amatir**.

Repo ini berdiri sendiri, terpisah dari `idm-tools`. Tidak ada build step dan tidak
butuh server backend; seluruh halaman adalah HTML, CSS, JavaScript, dan aset statis.

## Menjalankan lokal

Dari root repo:

```bash
python3 -m http.server 8081 --bind 127.0.0.1
```

Lalu buka `http://127.0.0.1:8081/`.

## Struktur

- `index.html` — halaman utama
- `theme.css` — seluruh tampilan, tema gelap/terang, dan responsif
- `common.js` — toggle tema, menu mobile, filter karya, lightbox, dan form kontak
- `assets/` — gambar demo dan favicon

## Deploy ke Vercel

1. Import repo ini ke Vercel.
2. Framework preset: **Other**.
3. Build command: kosong.
4. Output directory: `.`.
5. Tambahkan domain `porto.daengdul.my.id` di **Settings → Domains**.
6. Di Cloudflare, arahkan CNAME `porto` ke target yang diberikan Vercel.
   Gunakan mode **DNS only** dulu agar Vercel bisa memverifikasi domain dan
   menerbitkan SSL. Setelah aktif, proxy Cloudflare bisa diaktifkan bila perlu.

## Yang perlu diganti

- **Email kontak** ada di `index.html` (link `mailto:`) dan `common.js`
  (`CONTACT_EMAIL`). Saat ini memakai `daengdul2@gmail.com`.
- **Testimoni** di bagian “Contoh testimoni” masih placeholder.
- **Nama project / karya** bisa disesuaikan di `index.html`.
- **Foto** di `assets/` berasal dari Unsplash untuk demo. Ganti dengan karya sendiri
  sebelum dipakai sebagai portofolio resmi.
