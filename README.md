# Dashboard Keuangan Kopi Senja

Dashboard keuangan interaktif yang **membaca data langsung dari Google Sheets**. Ubah angka di spreadsheet, dan dashboard ikut berubah tanpa mengedit kode.

🔗 **Demo:** https://tfandena1602-del.github.io/dashboard-sheets/

> Data simulasi untuk tujuan portofolio.

## Fitur
- Data diambil otomatis dari Google Sheets (publish to web, format CSV)
- Pilihan tahun 2025 / 2026
- Kartu ringkasan: Pendapatan, HPP, Operasional, Laba, Margin
- Tabel bulanan lengkap dengan margin per bulan
- Grafik batang (pendapatan dan laba) serta grafik donat (komposisi)
- Tampilan responsif di HP dan tablet

## Teknologi
HTML, CSS, JavaScript, Chart.js, Google Sheets

## Cara kerja
1. Data disimpan di Google Sheets dan dipublikasikan sebagai CSV.
2. JavaScript memakai `fetch` untuk mengambil CSV tersebut.
3. CSV diubah menjadi objek, dikelompokkan per tahun, lalu ditampilkan sebagai kartu, tabel, dan grafik.

## Catatan
Perubahan di Google Sheets muncul di dashboard setelah sekitar 5 menit (jeda dari Google).

## Pembuat
Dibuat oleh Dena sebagai proyek portofolio belajar web development.
