# Demo Statis — Generator SPJ Dana BOSP

Satu file HTML mandiri (`index.html`) berisi demo aplikasi Generator SPJ
Dana BOSP. Tanpa CDN / library eksternal — semua CSS & JS inline, jalan
offline dan bisa di-host statis (mis. GitHub Pages).

## Isi Demo

- **Dashboard** — saldo awal, penerimaan Rp54.125.000, pengeluaran
  Rp44.355.000, saldo akhir Rp13.020.000, ringkasan per bulan.
- **Profil Sekolah** — data contoh SDN Contoh 01 Sukamaju (read-only).
- **Transaksi** — 27 transaksi contoh Jan–Mar 2025 + filter bulan +
  kuitansi per transaksi dengan terbilang.
- **Import ARKAS** — panel penjelasan + simulasi hasil import (statis).
- **Report / Laporan** — menu 4 kelompok persis SIMPAN-BOS
  (Bulanan 20 tombol, Triwulan & Tahap 10, Semester 11, Tahunan 10).
  Laporan pembukuan (BKU Format C.1, Buku Pembantu Kas/Bank/Pajak,
  BOS K7A/K7, K7B, K7C, SPTJM format ARKAS, Rekapitulasi Belanja,
  BA Rekonsiliasi) dihitung langsung di browser dari data tertanam dan
  bisa dicetak (tombol Cetak → A4). Dokumen lain menampilkan pratinjau
  generik dari data periode yang sama.

Semua angka dihitung JavaScript dari data contoh yang sama persis dengan
`seed_demo.py` aplikasi penuh — bukan angka ketik manual.

## Menjalankan

Buka `index.html` langsung di browser, atau:

```bash
python3 -m http.server 8080   # lalu buka http://127.0.0.1:8080
```

## Aplikasi Penuh

Demo ini hanya pratinjau. Aplikasi penuh (Flask + SQLite) ada di
`../app/` — import ARKAS XLSX/CSV, input manual, batch print, dan
export Excel berjalan lokal di komputer sekolah.
