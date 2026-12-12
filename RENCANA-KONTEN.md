# Rencana Konten — Interior Baturaja

Total: **60 konten** dalam satu koleksi `src/content/posts/` (dibedakan frontmatter `category`).
5 klaster mengikuti [`master_riset_seo_geo.md`](./master_riset_seo_geo.md) bagian 6.

## Status Antrean (diperbarui 2026-11-25)
- **12 terbit**, **7 draft**, **0 bersiap terbit**.
- 48 draft lama hasil penulisan massal sudah dikarantina di `_karantina/2026-11-draft-massal/`
  (di luar `src/content/posts/`, diabaikan git). Alasan dan cara memakai ulangnya ada di
  `README.md` folder tersebut. Tujuh draft yang aktif sekarang adalah tujuh artikel
  yang ditulis ulang dengan alur `pakar-entity-seo` + `penulis-ahli` per artikel.
- Alur kerja: satu artikel per hari. Terbitkan hanya lewat
  `python3 _workflow/terbit.py terbit --site interiorbaturaja.web.id` dari folder induk.
- Lihat antrean terkini dengan `python3 _workflow/terbit.py daftar --site interiorbaturaja.web.id`.
- Tabel di bawah memakai tanda berikut pada kolom STATUS:
  - `TERBIT <tanggal>` = sudah tayang, punya `pubDate` dan `draft: false`.
  - `draft` = sudah ditulis, `draft: true`, belum punya gambar dan `pubDate`.
  - `belum` = belum ditulis.

### Tujuh draft aktif (2026-11-25)

| Klaster | Slug | Gambar |
| --- | --- | --- |
| Kitchen Set | `material-kitchen-set-zona-basah-kering-baturaja` | menunggu generate |
| Kitchen Set | `kitchen-set-pvc-anti-rayap-rumah-panggung-baturaja` | menunggu generate |
| Lemari & Kamar Set | `lemari-sliding-atau-swing-kamar-kecil-baturaja` | menunggu generate |
| Lemari & Kamar Set | `urutan-pesan-kamar-set-pengantin-sebelum-akad-baturaja` | menunggu generate |
| Backdrop & Partisi | `partisi-ruangan-backdrop-tv-aman-anak-baturaja` | menunggu generate |
| Toko & Booth | `pencahayaan-toko-rak-display-etalase-baturaja` | menunggu generate |
| Kantor & Instansi | `furnitur-mess-karyawan-tahan-penghuni-bergantian` | menunggu generate |

Prompt gambar ketujuhnya sudah tercatat di `_workflow/inbox-gambar/ANTREAN.md`. Setelah
gambar di-generate dan di-`sync`, artikel bisa diterbitkan satu per hari lewat `terbit.py`.

### Tujuh draft aktif batch baru (2026-12-04)

| Klaster | Slug | Gambar |
| --- | --- | --- |
| Kitchen Set | `backsplash-dan-top-table-granit-kitchen-set-baturaja` | menunggu generate |
| Lemari & Kamar Set | `ide-lemari-bawah-tangga-multifungsi-baturaja` | menunggu generate |
| Lemari & Kamar Set | `dipan-custom-laci-tersembunyi-kamar-kecil-baturaja` | menunggu generate |
| Backdrop & Partisi | `wallpanel-wpc-dan-kisi-kayu-ruang-tamu-baturaja` | menunggu generate |
| Backdrop & Partisi | `cara-menyembunyikan-kabel-tv-router-backdrop-custom` | menunggu generate |
| Backdrop & Partisi | `model-sekat-ruangan-mushola-minimalis-rumah` | menunggu generate |
| Toko & Booth | `booth-pameran-knock-down-instansi-umkm-oku-raya` | menunggu generate |

Ketujuh prompt gambar batch ini sudah tercatat di `_workflow/inbox-gambar/ANTREAN.md`
dan `heroImage` pada frontmatter sudah menunjuk path lokal sesuai slug.

### Tiga draft aktif batch baru (2026-12-09)

| Klaster | Judul | Slug | Gambar |
| --- | --- | --- | --- |
| Lemari & Kamar Set | Desain Walk-In Closet Minimalis Pintu Kaca dan LED Baturaja | `desain-walk-in-closet-minimalis-pintu-kaca-led-baturaja` | menunggu generate |
| Backdrop & Partisi | Partisi Gypsum atau Multipleks HPL untuk Rumah di Baturaja | `perbandingan-partisi-gypsum-vs-multipleks-hpl-baturaja` | menunggu generate |
| Toko & Booth | Standar Rak Display dan Meja Racik Apotek Kosmetik Baturaja | `standar-rak-display-meja-racik-apotek-kosmetik-baturaja` | menunggu generate |

Status penulisan (diperbarui 2026-12-09):

- [x] `desain-walk-in-closet-minimalis-pintu-kaca-led-baturaja` (Klaster 2, butir 17)
- [x] `perbandingan-partisi-gypsum-vs-multipleks-hpl-baturaja` (Klaster 3, butir 33)
- [x] `standar-rak-display-meja-racik-apotek-kosmetik-baturaja` (Klaster 4, butir 41)

Ketiga draft memakai `pubDate` kosong dan `draft: true`, menunggu gambar lalu
`terbit.py`. Prompt gambar sudah tercatat di `_workflow/inbox-gambar/ANTREAN.md`.

Lihat [`AGENTS.md`](./AGENTS.md) bagian Alur Kerja Harian untuk aturan lengkapnya.

## Klaster 1 — Kitchen Set & Area Dapur
| # | Judul | Kategori | File |
| --- | --- | --- | --- |
| 1 | Rincian Harga Kitchen Set per Meter di Baturaja | Blog | `harga-kitchen-set-per-meter-baturaja.md` |
| 2 | 7 Desain Kitchen Set Minimalis untuk Rumah Subsidi & Tipe 36 | Blog | `7-desain-kitchen-set-minimalis-rumah-subsidi-baturaja.md` |
| 3 | Multipleks atau PVC Board untuk Dapur Lembap di OKU | Blog | `multipleks-atau-pvc-board-kitchen-set-dapur-lembap.md` |
| 4 | Keunggulan Finishing HPL Taco untuk Kitchen Set Modern | Blog | `keunggulan-finishing-hpl-taco-kitchen-set.md` |
| 5 | Cara Menghitung Biaya Kitchen Set Sebelum Panggil Tukang | Blog | `cara-menghitung-biaya-kitchen-set-sebelum-panggil-tukang.md` |
| 6 | Desain Kitchen Set dengan Minibar untuk Rumah Modern | Blog | `desain-kitchen-set-minibar-rumah-modern-baturaja.md` |
| 7 | Perbedaan Kitchen Set Aluminium, Multipleks HPL, dan PVC | Blog | `perbedaan-kitchen-set-aluminium-multipleks-pvc.md` |
| 8 | Tips Memilih Engsel Soft-Close dan Rel Laci | Blog | `tips-memilih-engsel-soft-close-rel-laci-dapur.md` |
| 9 | Model Backsplash dan Top Table Granit untuk Kitchen Set HPL | Blog | `model-backsplash-top-table-granit-kitchen-set-hpl.md` |
| 10 | Kitchen Set Minimalis Putih HPL Taco — Amaraja Residence | Portfolio | `kitchen-set-minimalis-putih-amaraja-residence-baturaja.md` |
| 11 | Kitchen Set Huruf L Anti Rayap (PVC) — Air Paoh | Portfolio | `kitchen-set-huruf-l-pvc-air-paoh-baturaja.md` |
| 12 | Kitchen Set Modern & Minibar HPL Motif Kayu — Gumawang Belitang | Portfolio | `kitchen-set-minibar-hpl-kayu-gumawang-belitang.md` |

## Klaster 2 — Lemari Custom, Kamar Set & Penyimpanan
| # | Judul | Kategori | File |
| --- | --- | --- | --- |
| 13 | Harga Lemari Pakaian Custom HPL Full Plafon di Baturaja | Blog | `harga-lemari-pakaian-custom-hpl-full-plafon-baturaja.md` |
| 14 | Keuntungan Lemari Pintu Sliding untuk Kamar Tidur Sempit | Blog | `keuntungan-lemari-pintu-sliding-kamar-sempit.md` |
| 15 | Paket Kamar Set Pengantin Baru di Baturaja | Blog | `paket-kamar-set-pengantin-baturaja.md` |
| 16 | 8 Ide Lemari Bawah Tangga Multifungsi | Blog | `ide-lemari-bawah-tangga-multifungsi.md` |
| 17 | Desain Walk-In Closet Minimalis dengan Pintu Kaca dan LED | Blog | `desain-walk-in-closet-minimalis-pintu-kaca-led.md` |
| 18 | ~~Cara Mencegah Lemari Multipleks Berjamur Saat Musim Hujan~~ (Terbit 2026-11-24, judul final: Cara Mencegah Lemari Multipleks Berjamur Musim Hujan) | Blog | `cara-mencegah-lemari-multipleks-berjamur-musim-hujan.md` |
| 19 | Desain Kamar Tidur Anak Custom: Tempat Tidur Tingkat | Blog | `desain-kamar-tidur-anak-custom-tempat-tidur-tingkat.md` |
| 20 | Lemari Custom Workshop vs Lemari Pabrikan Toko | Blog | `lemari-custom-workshop-vs-lemari-pabrikan.md` |
| 21 | Inspirasi Dipan Custom dengan Laci Tersembunyi (Storage Bed) | Blog | `inspirasi-dipan-custom-storage-bed-laci.md` |
| 22 | Lemari Sliding Full Plafon & Meja Rias LED — Sukaraya | Portfolio | `lemari-sliding-full-plafon-meja-rias-sukaraya-baturaja.md` |
| 23 | Lemari Bawah Tangga HPL Serat Kayu — Kemelak | Portfolio | `lemari-bawah-tangga-hpl-serat-kayu-kemelak-baturaja.md` |
| 24 | Kamar Set Utama Custom — Muaradua, OKU Selatan | Portfolio | `kamar-set-utama-custom-muaradua-oku-selatan.md` |

## Klaster 3 — Ruang Tamu, Partisi & Backdrop TV
| # | Judul | Kategori | File |
| --- | --- | --- | --- |
| 25 | 10 Model Partisi Ruangan Minimalis Dua Sisi | Blog | `10-model-partisi-ruangan-minimalis-dua-sisi.md` |
| 26 | Harga Backdrop TV Minimalis HPL + LED di Baturaja | Blog | `harga-backdrop-tv-minimalis-hpl-led-baturaja.md` |
| 27 | Desain Partisi Sliding untuk Rumah dan Ruang Rapat | Blog | `desain-partisi-sliding-rumah-dan-ruang-rapat.md` |
| 28 | Wallpanel WPC dan Kisi-Kisi Kayu untuk Ruang Tamu | Blog | `wallpanel-wpc-dan-kisi-kayu-ruang-tamu.md` |
| 29 | Ide Rak Sepatu Custom Menyatu Bangku Duduk (Foyer) | Blog | `ide-rak-sepatu-custom-foyer-pintu-masuk.md` |
| 30 | Kombinasi Warna HPL Motif Kayu dan Marmer untuk Backdrop TV | Blog | `kombinasi-warna-hpl-kayu-dan-marmer-backdrop-tv.md` |
| 31 | Cara Menyembunyikan Kabel TV dan Router WiFi | Blog | `cara-menyembunyikan-kabel-tv-router-backdrop-custom.md` |
| 32 | Model Sekat Ruangan Mushola Minimalis di Dalam Rumah | Blog | `model-sekat-ruangan-mushola-minimalis-rumah.md` |
| 33 | Perbandingan Partisi Gypsum vs Partisi Multipleks HPL | Blog | `perbandingan-partisi-gypsum-vs-multipleks-hpl.md` |
| 34 | Backdrop TV Marmer & WPC Fluted Panel — Sekar Jaya | Portfolio | `backdrop-tv-marmer-wpc-fluted-sekar-jaya-baturaja.md` |
| 35 | Partisi Dua Sisi Penyekat Ruang Tamu — Tanjung Baru | Portfolio | `partisi-dua-sisi-tanjung-baru-baturaja.md` |
| 36 | Backdrop TV Minimalis & Credenza Gantung — Tanjung Enim | Portfolio | `backdrop-tv-credenza-gantung-tanjung-enim.md` |

## Klaster 4 — Interior Kantor, Toko, Mall & Booth
| # | Judul | Kategori | File |
| --- | --- | --- | --- |
| 37 | Interior Kantor Dinas di Baturaja, Martapura & Muaradua | Blog | `interior-kantor-dinas-baturaja-martapura-muaradua.md` |
| 38 | Kontraktor Tenant Mall & Island Booth Citimall | Blog | `kontraktor-tenant-mall-island-booth-citimall.md` |
| 39 | Booth Pameran Knock-Down untuk Instansi dan UMKM | Blog | `booth-pameran-knock-down-instansi-umkm-oku-raya.md` |
| 40 | Renovasi Interior Toko: Rak Display, Etalase & Kasir | Blog | `renovasi-interior-toko-rak-display-etalase-kasir.md` |
| 41 | Standar Rak Display dan Meja Racik Apotek & Kosmetik | Blog | `standar-rak-display-meja-racik-apotek-kosmetik.md` |
| 42 | ~~Desain Interior Kafe, Bakery & Coffee Shop Hemat Budget~~ (Terbit 2026-11-22, judul final: Desain Interior Kafe dan Coffee Shop Hemat Budget Baturaja) | Blog | `desain-interior-kafe-bakery-hemat-budget-baturaja.md` |
| 43 | Interior Mess Karyawan & Kantor Kontraktor Tambang | Blog | `interior-mess-karyawan-kantor-tambang-tanjung-enim.md` |
| 44 | Tips Desain Pencahayaan Etalase dan Rak Display | Blog | `tips-pencahayaan-etalase-rak-display-toko.md` |
| 45 | Kontraktor Interior Homestay, Villa & Restoran Danau Ranau | Blog | `kontraktor-interior-homestay-villa-danau-ranau.md` |
| 46 | Meja Resepsionis & Backdrop Pelayanan Dinas — Martapura | Portfolio | `meja-resepsionis-backdrop-pelayanan-martapura.md` |
| 47 | Island Booth & Display Kiosk Tenant Citimall Baturaja | Portfolio | `island-booth-display-tenant-citimall-baturaja.md` |
| 48 | Fit-Out Toko Kosmetik & Butik — Pasar Baru Baturaja | Portfolio | `fit-out-toko-kosmetik-butik-pasar-baru-baturaja.md` |

## Klaster 5 — Edukasi Material, Harga, Proses & Lokalitas
| # | Judul | Kategori | File |
| --- | --- | --- | --- |
| 49 | Daftar Harga Jasa Pembuatan Interior & Furniture Custom | Blog | `daftar-harga-jasa-interior-furniture-custom-baturaja.md` |
| 50 | Mengapa Memilih Jasa Interior dengan Workshop Sendiri | Blog | `mengapa-pilih-jasa-interior-workshop-sendiri.md` |
| 51 | Multipleks vs Blockboard vs MDF | Blog | `multipleks-vs-blockboard-vs-mdf.md` |
| 52 | Finishing HPL dan Cat Duco: Kelebihan dan Beda Harga | Blog | `finishing-hpl-dan-cat-duco-perbedaan-harga.md` |
| 53 | Tahapan Pemesanan Interior Custom: Survei hingga Garansi | Blog | `tahapan-pemesanan-interior-custom-survei-garansi.md` |
| 54 | 5 Kesalahan Saat Memesan Kitchen Set & Furniture Custom | Blog | `5-kesalahan-memesan-kitchen-set-furniture-custom.md` |
| 55 | Katalog Motif HPL Taco Paling Laris di Baturaja | Blog | `katalog-motif-hpl-taco-laris-baturaja.md` |
| 56 | Panduan Merawat Furniture HPL Agar Tidak Mengelupas | Blog | `panduan-merawat-furniture-hpl-agar-tidak-mengelupas.md` |
| 57 | Booth Pameran Knock-Down — Pameran Pembangunan OKU Raya | Portfolio | `booth-pameran-knock-down-pameran-pembangunan-oku.md` |
| 58 | Berapa Lama Proses Kitchen Set dan Kamar Set di Workshop | Blog | `berapa-lama-proses-kitchen-set-dan-kamar-set.md` |
| 59 | Cara Membaca RAB Interior Agar Sesuai Budget | Blog | `cara-membaca-rab-interior-sesuai-budget.md` |
| 60 | Full Furnished Rumah Baru — Tanjung Agung, Baturaja | Portfolio | `full-furnished-rumah-baru-tanjung-agung-baturaja.md` |

---

## Batch Draft Desember 2026 (4 Artikel)

| Klaster | Judul | Kategori | File.md | Status |
| --- | --- | --- | --- | --- |
| Edukasi & Material | Multipleks, Blockboard, dan MDF untuk Furnitur di Baturaja | Blog | `multipleks-blockboard-mdf-furnitur-baturaja.md` | draf |
| Interior Kantor & Instansi | Interior Mess dan Kantor Kontraktor Tambang Tanjung Enim | Blog | `interior-mess-karyawan-kantor-tambang-tanjung-enim.md` | draf |
| Edukasi & Material | Tahapan Pesan Interior Custom: Survei sampai Garansi | Blog | `tahapan-pemesanan-interior-custom-survei-garansi.md` | draf |
| Kitchen Set | Memilih Engsel Soft Close dan Rel Laci untuk Dapur Baturaja | Blog | `tips-memilih-engsel-soft-close-rel-laci-dapur.md` | draf |

Keempat draft memakai `draft: true` tanpa `pubDate` (mengikuti pola project ini) dan
`heroImage` lokal sesuai slug. Prompt gambar tercatat di `_workflow/inbox-gambar/ANTREAN.md`.

---

## Regenerate setelah menambah konten
`scripts/generate-og.mjs` otomatis membuat OG image per artikel saat `npm run build`.
Tidak perlu mendaftarkan file secara manual.
