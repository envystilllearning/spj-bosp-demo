# Demo Web — Generator SPJ Dana BOSP (Import File di Browser)

Satu file HTML mandiri (`index.html`) berisi demo aplikasi Generator SPJ
Dana BOSP. Tanpa CDN / library eksternal — semua CSS & JS inline (termasuk
parser CSV & XLSX vanilla), jalan offline dan bisa di-host statis
(mis. GitHub Pages).

## Fitur Import File Sendiri (100% di browser)

- Tab **Import ARKAS**: unggah ekspor BKU ARKAS **.xlsx / .csv** — file
  diproses seluruhnya di perangkat pengguna, **tidak diupload ke server
  mana pun**.
- Pipeline sama seperti aplikasi penuh: deteksi header di 15 baris
  pertama, mapper varian nama kolom, sanitizer nominal Indonesia &
  tanggal (termasuk tanggal serial Excel), skip baris subtotal/kosong,
  tolak duplikat, peringatan tanpa nomor bukti / di luar tahun anggaran.
- Hasil import **menggantikan data contoh** di Dashboard, Transaksi, dan
  semua Laporan; import berikutnya menambah data (duplikat tertolak).
- Dataset hasil import + profil tersimpan di **localStorage** browser
  (kunci `spjbosp.demo.v1.*`), jadi tidak hilang saat halaman ditutup.
  Tombol **Kembali ke Data Contoh** mereset ke data bawaan.
- Tab **Profil Sekolah** kini berupa form yang bisa diedit (nama sekolah,
  NPSN, alamat, kepsek/bendahara, saldo awal, tahun anggaran) dan ikut
  tersimpan lokal — kop laporan memakai profil pengguna sendiri.

## Isi Demo

- **Dashboard** — dengan data contoh: saldo awal Rp3.250.000, penerimaan
  Rp54.125.000, pengeluaran Rp44.355.000, saldo akhir Rp13.020.000,
  ringkasan per bulan. Ikut berubah mengikuti data import.
- **Profil Sekolah** — form editable (bawaan: SDN Contoh 01 Sukamaju).
- **Transaksi** — 27 transaksi contoh Jan–Mar 2025 + filter bulan +
  kuitansi per transaksi dengan terbilang.
- **Import ARKAS** — import file beneran di browser (lihat di atas).
- **Report / Laporan** — menu 4 kelompok persis SIMPAN-BOS
  (Bulanan 20 tombol, Triwulan & Tahap 10, Semester 11, Tahunan 10).
  Laporan pembukuan (BKU Format C.1, Buku Pembantu Kas/Bank/Pajak,
  BOS K7A/K7, K7B, K7C, SPTJM format ARKAS, Rekapitulasi Belanja,
  BA Rekonsiliasi) dihitung langsung di browser dari data aktif dan
  bisa dicetak (tombol Cetak → A4). Dokumen lain menampilkan pratinjau
  generik dari data periode yang sama.

Semua angka data contoh dihitung JavaScript dari data yang sama persis
dengan `seed_demo.py` aplikasi penuh — bukan angka ketik manual.

## Menjalankan

Buka `index.html` langsung di browser, atau:

```bash
python3 -m http.server 8080   # lalu buka http://127.0.0.1:8080
```

## Aplikasi Penuh

Aplikasi penuh (Flask + SQLite) ada di `../app/` — basis data persisten,
input manual, batch print, dan export Excel; berjalan lokal di komputer
sekolah.
