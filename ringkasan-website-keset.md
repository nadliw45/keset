# Ringkasan website Keset

## File yang dibuat
- `index.html`: situs statis responsif satu halaman, berbahasa Indonesia, menampilkan 11 referensi desain dengan ringkasan, kategori, tautan sumber, filter kategori, jalur belajar, dan disclaimer.
- `README.md`: penjelasan proyek dan cara membuka lokal.
- `.github/workflows/pages.yml`: deploy otomatis GitHub Pages saat push ke `main` atau dijalankan manual.

## Desain & aksesibilitas
Arah visual editorial memakai kanvas krem, biru elektrik, aksen lime dan koral, ilustrasi geometris CSS, tipografi sistem, kartu katalog, serta filter kategori. Layout mobile-first, keyboard focus terlihat, tautan eksternal aman, skip-link, label navigasi, live region untuk hasil filter, dan dukungan `prefers-reduced-motion`. Tidak ada font, gambar, atau dependensi eksternal.

Situs menegaskan bahwa materi publik tidak membuat model/produk/API AI otomatis gratis. Gemini Frontend Design dijelaskan sebagai skill di Gemini DemoLab, bukan produk Google yang didukung resmi.

## Lihat situs
- Kode: https://github.com/nadliw45/keset
- GitHub Pages (target): https://nadliw45.github.io/keset/
- Buka lokal: unduh repo lalu buka `index.html`.

Untuk publikasi pertama kali, aktifkan GitHub Pages dengan sumber **GitHub Actions** di Settings → Pages. Setelah itu workflow akan membangun artifact situs statis dan menerbitkannya otomatis dari branch `main`.
