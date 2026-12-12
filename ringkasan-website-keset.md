# Ringkasan website Keset

## File yang dibuat
- `index.html`: situs statis responsif satu halaman, berbahasa Indonesia, menampilkan 11 referensi desain dengan ringkasan, kategori, tautan sumber, filter kategori, jalur belajar, dan disclaimer.
- `README.md`: penjelasan proyek, cara membuka lokal, dan langkah awal Pages.
- `.github/workflows/pages.yml`: workflow deploy GitHub Pages otomatis saat push ke `main` atau dijalankan manual.

## Desain & aksesibilitas
Arah visual editorial memakai kanvas krem, biru elektrik, aksen lime dan koral, ilustrasi geometris CSS, tipografi sistem, kartu katalog, serta filter kategori. Layout mobile-first, keyboard focus terlihat, tautan eksternal aman, skip-link, label navigasi, live region untuk hasil filter, dan dukungan `prefers-reduced-motion`. Tidak ada font, gambar, atau dependensi eksternal.

Situs menegaskan bahwa materi publik tidak membuat model/produk/API AI otomatis gratis. Gemini Frontend Design dijelaskan sebagai skill di Gemini DemoLab, bukan produk Google yang didukung resmi.

## Repo & publikasi
- Repo: https://github.com/nadliw45/keset
- URL Pages yang dituju: https://nadliw45.github.io/keset/
- Status saat ini: file dan workflow sudah di-commit ke `main`, tetapi Pages belum aktif. Workflow pertama gagal karena repositori belum mengaktifkan/configure Pages untuk GitHub Actions; URL publik saat ini merespons 404. Lihat [run pertama](https://github.com/nadliw45/keset/actions/runs/48958802499).
- Langkah yang tersisa: di GitHub, buka Settings → Pages, pilih **GitHub Actions** sebagai source, lalu rerun workflow. Setelah deployment sukses, URL Pages di atas dapat dibuka.

Untuk melihat sebelum publikasi, unduh repo lalu buka `index.html` langsung di browser.
