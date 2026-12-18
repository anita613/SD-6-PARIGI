# SD-6-PARIGI
Website profil interaktif UPTD SD Negeri 6 Parigi (Kab. Muna, Sultra) — menampilkan data resmi sekolah, Akreditasi B, peta satelit sebaran SD di Kecamatan Parigi, statistik &amp; pembaruan data siswa, serta lini masa prestasi dengan animasi Lenis, GSAP ScrollTrigger, dan Motion.
# Profil UPTD SD Negeri 6 Parigi

Website profil sekolah interaktif satu halaman untuk **UPTD SD Negeri 6 Parigi** (NPSN `40400801`), Kecamatan Parigi, Kabupaten Muna, Sulawesi Tenggara. Dibangun dengan tampilan modern dan elegan menggunakan tipografi *Playfair Display* & *Inter*, serta responsif di perangkat seluler maupun desktop.

## Fitur Utama
- **Profil, Legalitas & Akreditasi:** Informasi resmi sekolah, Kepala Sekolah saat ini (**Wa Ode Siti Rosiana**), Operator, SK Operasional, serta rincian **Akreditasi B** (`30/BANP-SM/SULTRA/SK/IX/2018`).
- **Statistik Interaktif & Pembaruan Data Siswa:** Grafik komposisi siswa dan kualitas guru (Chart.js) lengkap dengan panel **Perbarui Data** (input manual & impor CSV/JSON) yang tersimpan lokal di browser (`localStorage`).
- **Prestasi & Penghargaan (1970–2025):** Lini masa penetapan dan program resmi yang terverifikasi (termasuk Sekolah Penggerak Tahap 2, BOSP Kinerja 2025, Pembelajaran Mendalam, dan Koding & AI) serta formulir untuk menambahkan catatan prestasi lomba siswa.
- **Peta Satelit Realistis:** Peta interaktif Leaflet dengan lapisan **Satelit (Esri World Imagery)**, **Peta Jalan**, dan **Topografi**, menampilkan perbandingan titik lokasi SDN 6 Parigi (Kemendikdasmen & Google Maps) beserta 6 SD Negeri lain di Kecamatan Parigi.
- **Animasi Halus:** Integrasi **Lenis** (*smooth scroll*), **GSAP + ScrollTrigger** (animasi judul muncul per kata saat *scroll*), dan **Motion** (animasi masuk dan *hover* kartu).
- **Sekolah di Sekitar:** Pencarian dan filter daftar 15 sekolah terdekat berdasarkan status dan jenjang.

## Teknologi
- HTML5, Tailwind CSS
- Chart.js, Leaflet.js (ArcGIS MapServer tiles), Lucide Icons
- GSAP + ScrollTrigger, Lenis, Motion

## Sumber Data
Data dihimpun dari direktori publik resmi [Sekolah Kita Kemendikdasmen](https://sekolah.data.kemendikdasmen.go.id/profil-sekolah/D00DAFC9-30F5-E011-837E-F1E2CAD7105E), DaftarSekolah.net, TKA.ID, Data Sekolah Indonesia (Zekolah), dan Google Maps.

---
Dibuat oleh **Sri Anita**
