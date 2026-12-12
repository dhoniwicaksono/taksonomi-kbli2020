# Taksonomi KBLI 2020 (peta interaktif)

Tiga file statis, harus berada di folder yang sama:
- index.html
- kbli_tree.json (hierarki kode dan judul)
- kbli_desc.json (deskripsi tiap kode, dimuat saat panel Deskripsi dibuka)

## Menayangkan di GitHub Pages
1. Buat repositori baru di github.com (mis. `taksonomi-kbli`), set Public.
2. Add file > Upload files: unggah `index.html`, `kbli_tree.json`, dan `kbli_desc.json` (juga README ini), lalu Commit.
3. Settings > Pages > Source: Deploy from a branch > Branch `main`, folder `/ (root)` > Save.
4. Tunggu 1-2 menit. Alamat: https://<username>.github.io/taksonomi-kbli/

Uji lokal: jalankan `python -m http.server` di folder ini lalu buka http://localhost:8000
(membuka index.html langsung dari disk tidak akan memuat data karena browser memblokir fetch).

## Sumber dan batasan
- Struktur, judul, dan deskripsi: KBLI 2020, Badan Pusat Statistik (hasil ekstraksi otomatis dari PDF; periksa ke dokumen asli untuk rujukan resmi).
- Warna zona: hasil pemetaan model v06 berdasarkan tabel ITBX RDTR Sleman Utara; bukan keputusan zonasi final.
