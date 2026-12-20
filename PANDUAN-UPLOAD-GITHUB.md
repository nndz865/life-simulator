# Panduan upload ke GitHub Release (untuk Katia)

Lingkungan Muse tidak terhubung ke akun GitHub-mu, jadi upload dilakukan
dari akunmu sendiri — jangan pernah membagikan password/token GitHub
lewat chat, termasuk ke Muse.

## Cara tercepat (lewat browser, tanpa install apa pun)
1. Buka github.com, login, klik **+ → New repository**.
   Nama usulan: `life-simulator`. Pilih **Public**. Centang
   "Add a README file" TIDAK perlu (sudah ada di paket ini).
2. Di repositori baru: **uploading an existing file** → seret berkas
   `README.md`, `CHANGELOG.md`, `LICENSE`, `life-simulator.html`,
   `SHA256SUMS.txt`, dan folder `.github` (berisi workflow GitHub
   Pages) dari paket ini → Commit.
   Alternatif lewat git juga aman — paket bersih ini sudah berisi commit
   awal dengan build final:
   `git remote add origin https://github.com/<username>/life-simulator.git`
   lalu `git push -u origin main`.
3. Klik **Releases → Create a new release**.
   - Tag: `v1.1.0` (Create new tag)
   - Title: `Life Simulator v1.1.0`
   - Description: salin isi `RELEASE-NOTES-v1.1.0.md`
   - Lampirkan berkas `life-simulator.html` dan `SHA256SUMS.txt`
     sebagai asset
   - **Publish release**
4. Bagikan tautan Releases ke siapa pun; mereka unduh
   `life-simulator.html` dan langsung main offline.

## Rilis berikutnya
Minta Muse menyiapkan berkas HTML + catatan rilis versi baru, lalu ulangi
langkah 3 dengan tag baru (mis. `v1.2.0`).

## GitHub Pages (main langsung dari tautan)
Paket ini sudah berisi workflow `.github/workflows/pages.yml` yang
menerbitkan game ke GitHub Pages setiap push ke branch `main`.
Aktifkan sekali: **Settings → Pages → Source: GitHub Actions**.
Setelah workflow pertama selesai, game bisa dimainkan langsung dari
`https://<username>.github.io/life-simulator/`.
