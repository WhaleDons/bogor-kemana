# Bogor Kemana — Website Publik

Paket website statis siap hosting gratis. Alamat rencana: https://whaledons.github.io/bogor-kemana/

## Isi
- `index.html` — halaman utama (135 tempat, 27 per kategori, pencarian, peta, tombol Ke Lokasi Google Maps)
- `cafe-view-gunung/`, `curug-air-terjun/`, `wisata-keluarga/`, `kuliner-bogor/`, `santai-pemandangan/` — halaman kategori untuk SEO (27 tempat masing-masing)
- `assets/` — 135 foto tempat (WebP, lazy-load) + hero + peta + pustaka peta
- `icons/`, `favicon.png`, `manifest.webmanifest` — ikon resmi + PWA (tambah ke layar utama)
- `robots.txt`, `sitemap.xml`, `404.html`, `.nojekyll`

## Deploy GitHub Pages (gratis, sekali otorisasi)
1. Sambungkan GitHub lewat link otorisasi dari Jhon (akun whaledhone), pilih/buat repo publik `bogor-kemana`.
2. Push isi folder ini ke branch `main`.
3. Di repo: Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.
4. Alamat jadi https://whaledons.github.io/bogor-kemana/ (canonical/sitemap sudah menunjuk ke alamat ini).

Alternatif: Vercel gratis — sambungkan Vercel, import folder ini sebagai proyek statis. Kalau alamat final beda dari github.io, canonical/OG/sitemap/robots harus diganti ke alamat final sebelum submit ke Google.

## Google Search Console (sesudah online, pakai akun Google user)
1. Buka search.google.com/search-console, tambah properti URL-prefix: https://whaledons.github.io/bogor-kemana/
2. Verifikasi kepemilikan: pilih metode tag HTML, kirim kodenya ke Jhon untuk dipasang di index.html, lalu klik Verifikasi. (Atau metode file HTML: unduh file verifikasi, kirim ke Jhon untuk ditaruh di root website.)
3. Menu Sitemap → masukkan `sitemap.xml` → Kirim.
4. Menu Inspeksi URL → masukkan alamat utama → Minta pengindeksan.
Catatan jujur: muncul di Google butuh waktu (hari sampai minggu), tidak instan, tidak ada jaminan peringkat 1. Makin ramai dari TikTok/Instagram, makin cepat dikenali.

## Catatan
- Foto masih foto internet contoh; ganti/izin dulu sebelum Play Store/monetisasi besar.
- Jam buka bisa berubah; cek lagi sebelum berangkat (sudah ditulis di website).
