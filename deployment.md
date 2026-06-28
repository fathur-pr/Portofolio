# Panduan Deploy Gratis

## Opsi 1 — GitHub Pages
Cocok untuk portofolio statis seperti template ini.

1. Buat repository baru di GitHub, contoh: `portfolio`.
2. Upload semua file ke repository.
3. Masuk ke `Settings` → `Pages`.
4. Pada bagian source, pilih branch `main` dan folder `/root`.
5. Simpan, lalu GitHub akan memberi link website.

## Opsi 2 — Vercel
Cocok untuk portfolio React/Next.js atau static site.

1. Login Vercel menggunakan GitHub.
2. Import repository portfolio.
3. Klik Deploy.
4. Vercel akan membuat URL otomatis.

## Opsi 3 — Netlify
Cocok untuk static site dan frontend.

1. Login Netlify.
2. Pilih “Add new site” → “Import from Git”.
3. Pilih repository.
4. Build command kosongkan untuk HTML statis.
5. Publish directory isi `/` atau root project.

## Opsi 4 — Cloudflare Pages
Cocok untuk static site dengan bandwidth besar.

1. Login Cloudflare.
2. Masuk Workers & Pages.
3. Connect to Git.
4. Pilih repository.
5. Deploy.

## Untuk Aplikasi Backend
Untuk Laravel, PHP Native, Python Flask/FastAPI, atau aplikasi dengan database:
- Simpan source code di GitHub.
- Buat demo online terpisah.
- Pakai database dummy.
- Sediakan akun demo.
- Nonaktifkan fitur berbahaya seperti hapus permanen, upload bebas, dan ekspor data sensitif.
