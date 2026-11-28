# Project page: Hierarchical Skeleton-Based Recognition of Daily Activities and HOI

Halaman proyek paper SS2 untuk GitHub Pages. Gaya mengikuti contoh lab (https://topological-roadmaps.github.io/).
Semua angka sama dengan paper v7 (`data_uji/template paper/paper_SS2_draft_v7.pdf`) dan TESTING_RESULTS.md.

## Isi folder
- `index.html`: halaman utama (banner + video, ringkasan, abstrak, Technical Approach, Results, Limitations, Code, BibTeX, Authors)
- `static/style.css`: gaya dari contoh lab + tambahan tabel/kartu hasil
- `static/images/`: logo Telkom, diagram hierarki & arsitektur, grafik hasil (dari `data_uji/laporan_20261121/grafik_en/`)
- `static/videos/teaser.mp4` (40 s, latar banner) dan `presentation.mp4` (uji sistem SIS1_tiwi 26 Nov, kecepatan 2×)
- `.nojekyll`: supaya GitHub Pages tidak memproses folder `static/`

## Lihat di Jetson sebelum diunggah
    cd ~/TA_SS2/web_proyek && python3 -m http.server 8000
lalu buka http://localhost:8000 di Firefox.

## Unggah ke GitHub Pages
1. Di github.com buat repository publik baru. Contoh lab memakai organisasi bernama sesuai proyek
   (`topological-roadmaps` → `topological-roadmaps.github.io`). Pilihan:
   - organisasi baru, misalnya `daily-activity-hoi`, lalu repository bernama `daily-activity-hoi.github.io`
     → alamat `https://daily-activity-hoi.github.io/`; atau
   - di akun sendiri, repository `daily-activity-hoi` → alamat `https://<username>.github.io/daily-activity-hoi/`.
2. Unggah seluruh isi folder `web_proyek/` (bukan foldernya) ke root repository: "Add file → Upload files", atau:
       cd ~/TA_SS2/web_proyek
       git init && git add . && git commit -m "Project page"
       git branch -M main
       git remote add origin https://github.com/<akun-atau-org>/<repo>.git
       git push -u origin main
3. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
   Dalam 1–2 menit halaman aktif.

## Yang perlu diisi/diganti nanti
- Tombol "Paper (soon)": setelah paper terbit, ganti `<span class="button off">` dengan `<a class="button" href="LINK">`.
- Bagian Code: tambahkan link repository kode bila sudah dirilis.
- Video menampilkan wajah peraga (Tiwi). Kalau ingin memakai video April/Tamara, minta izin mereka dulu karena halaman ini publik.
