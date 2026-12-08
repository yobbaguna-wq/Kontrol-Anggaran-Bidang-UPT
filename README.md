# Kontrol Anggaran Bidang UPT

Aplikasi PWA untuk kontrol anggaran, breakdown bulanan, rencana SPJ, realisasi, dan rekap tahunan.

## Berkas
- `index.html`: aplikasi utama (v43.3.2)
- `vendor/xlsx.bundle.js`: pustaka Excel (xlsx-js-style 1.2.0) disimpan lokal agar ekspor/impor Excel tetap berjalan offline
- `manifest.webmanifest`: identitas PWA
- `sw.js`: cache aplikasi dan pembaruan versi
- `icons/`: ikon aplikasi dan ikon layar utama iOS

## GitHub Pages
Publikasikan dari branch `main`, folder `/(root)`.

## Penggunaan dan data
Data tersimpan secara lokal pada browser/perangkat. Pertukaran data antarpengguna dilakukan dengan Ekspor Database JSON dan Impor Database JSON. Impor menggantikan data untuk tahun anggaran yang sama. Buat cadangan sebelum impor.

Jangan unggah Database JSON berisi data anggaran ke repositori publik.

## Perubahan v43.0.0
- Realisasi: posisi tabel dan kursor tidak lagi kembali ke awal setelah mengetik nominal; Enter = simpan lalu turun ke rekening berikutnya.
- Realisasi tetap dijabarkan Januari–Desember dalam satu tabel (v43.1.0).
- Tombol Excel dan Database digabung dalam menu ▾; pilihan tahun hanya yang berisi data + tahun berikutnya.
- Teks petunjuk panjang dilipat menjadi "ⓘ Petunjuk".
- Rekap Tahunan fokus pada tabel; ringkasan angka ada di Dashboard.
- Pengingat mingguan untuk Ekspor Database (cadangan).
- v43.2.0: Dashboard menampilkan bagan lingkaran dan tabel serapan (%) per Program/Kegiatan/Sub Kegiatan/Aktivitas/Rekening; panel Rencana Bulan Terdekat dihapus.
- v43.3.0: Dashboard menambah Kurva S kumulatif, Deviasi rencana vs realisasi (pilih s.d. bulan), dan panel Perlu Perhatian; panel Rencana vs Realisasi Bulanan dan Kontrol Anggaran diganti.
