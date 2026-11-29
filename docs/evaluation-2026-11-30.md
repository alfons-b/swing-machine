# Evaluasi minggu pengumpulan data (21–29 Nov 2026) dan keputusan untuk 30 Nov

Ringkas: datanya tumbuh, dan seluruh rantai sudah lengkap dan teruji:
data → fitur → label → model → rekomendasi → backtest.

Hasilnya jujur: **belum ada model yang layak dipakai untuk uang sungguhan.** Di tahun yang
turun ini, pilihan terbaik model pun masih rugi setelah biaya. Sistem sudah bisa menahan diri,
tetapi tidak di semua model (lihat §3).

## 1. Data

| | 21 Nov (awal) | 29 Nov | Perubahan |
|---|---|---|---|
| Instrumen di master | 923 | 950 | +27 (daftar saham IDX 22 Nov) |
| Saham dengan ±1 tahun riwayat (≥200 bar) | 422 | 534 | +112 |
| Bar harga harian | 101.243 | 129.617 | +28.374 |
| Saham dengan data aksi korporasi | 37 | 51 | +14 |
| Laporan keuangan | 6 (BBCA, ANTM) | 15 (9 emiten) | +9 dari unggahan Anda |
| Error kualitas data terbuka | 320 | 335 | harga pecahan dari vendor, ditolak dengan benar |

- **Run harian:** 9 dari 9 sehat (`docs/collection-log.md`).
- **Pengecekan harga terhadap vendor:** 56 lolos, 1 sudah diketahui (UNTR), 0 gagal.
- **Backup:** dibuat setiap hari dan diuji restore penuh hari ini. Jumlah baris semua tabel
  cocok.
- **Batas utama:** kuota EODHD gratis hanya 20 panggilan per hari.
  - Kuota itu dipakai untuk mengisi saham yang belum punya riwayat, jadi harga terbaru hanya
    ada untuk sekitar 15–45 saham per hari (OI-44).
  - Untuk sinyal live, seluruh pasar perlu diperbarui setiap hari.
  - Dengan kecepatan sekarang, sisa ±416 saham baru selesai diisi dalam sekitar 26 hari
    bursa.

## 2. Yang dibangun minggu ini

| Milestone | Isi | ADR |
|---|---|---|
| M2.1 | Fitur teknikal `tech_v1` (19 fitur, tanpa look-ahead) | 0013 |
| M2.2 | Label multi-horizon, bersih dari biaya Stockbit dan slippage | 0014 |
| M2.3 | Evaluasi walk-forward, 5 model kandidat, registri model dengan persetujuan manual | 0015 |
| M2.4 | Mesin rekomendasi BUY/WATCH/AVOID, level entry/stop/target, ukuran lot, registri sinyal yang tidak bisa diubah | 0016 |
| M3.1 | Backtester (eksekusi di open, biaya, slippage, lot 100, benchmark) | 0017 |
| Tambahan | Parser laporan keuangan untuk 10 tata letak emiten, PDF terenkripsi, riset aturan keluar, perbaikan penjadwal (404) | 0012, 0017 |

- Total tes: 292, CI hijau.

## 3. Temuan

1. **Model bisa mengurutkan saham.**
   - Ridge dan LightGBM regresi punya korelasi peringkat out-of-sample 0,13–0,19 dan positif
     di sekitar 75–80% hari.
   - Sumber utamanya volatilitas rendah: di tahun turun, saham yang tenang turun lebih
     sedikit.
2. **Biaya menentukan segalanya.**
   - Satu kali beli-jual makan sekitar 1% (harga ≥ Rp5.000) sampai sekitar 4% (< Rp100).
   - Median return bersih 5 hari −2,7%, dan 20% saham terbaik pilihan model pun rata-rata rugi.
3. **Skor mentah model terlalu percaya diri sekitar 3×.**
   - Return yang terjadi hanya sekitar 0,3× dari yang diprediksi.
   - Rekomendasi sekarang wajib memakai garis kalibrasi out-of-sample. Tanpanya, akan muncul
     BUY palsu.
4. **Backtest Mei–Nov 2026 (modal Rp100 juta):**
   - Ridge H5 dengan aturan sekarang: 0 trade, 0,0%.
   - LightGBM H10 dengan aturan sekarang: 82 trade, **−10,5%**.
   - Selalu membeli 20% teratas: −22% sampai −37%.
   - Beli rata semua saham: −22%.
5. **Aturan keluar:** tidak ada kombinasi stop/target dari 20 yang dicoba yang membuat
   "selalu beli" untung.
6. **Catatan statistik:** semua ini baru satu tahun dan satu kondisi pasar (turun). Ini bukti
   awal, bukan kesimpulan.

## 4. Keputusan yang perlu Anda ambil

| # | Keputusan | Pilihan | Rekomendasi saya |
|---|---|---|---|
| 1 | **Sumber data harian seluruh pasar** (OI-44) | (a) Anda mengunduh file "Ringkasan Saham" IDX setiap hari dan saya impor (gratis, manual). (b) Paket EODHD berbayar dengan bulk EOD (melanggar budget Rp0). (c) Tetap gratis: riwayat lengkap dalam sekitar 26 hari bursa, sinyal live belum bisa. | (c) sampai riwayat lengkap, lalu (a) bila Anda bersedia 2 menit sehari |
| 2 | **Persetujuan model** | Setujui salah satu dari 8 kandidat, atau jangan setujui dulu | **Jangan setujui dulu.** Ridge tidak pernah trade; LightGBM H10 rugi −10,5% |
| 3 | **Parameter sinyal** (`config/trading.yaml` → `signals`) | Ambang +0,5%, stop 1,5 ATR, target 2R, risiko 1% per trade | Pertahankan. Uji ulang hipotesis "H10 tanpa stop" hanya dengan data setelah 27 Nov |
| 4 | **Tanggal delisting** (OI-37: ARDO, SBAT, TELE, TOYS, XCID, XCIS) | Anda kirim daftarnya | Diperlukan agar backtest bebas bias survivorship |
| 5 | **Laporan keuangan** | FY2025 untuk BBRI, BBNI, BMRI, TLKM, ASII, UNVR, ICBP, INDF; Q3 2026 untuk BMRI | Kirim PDF di chat; PER/ROE butuh FY2025 |
| 6 | **Jadwal harian** | Lanjutkan atau berhenti | Sudah saya hentikan sesuai rencana (29 Nov). Aktifkan lagi bila memilih 1(c) |
| 7 | **Token EODHD** | Token ini pernah ditempel di chat | Ganti token setelah memutuskan #6. Bila jadwal dilanjutkan, perbarui `.env` di sesi yang sama |
| 8 | **Phase 5 (dashboard, Telegram, dll.)** | Butuh akun Anda (Supabase, Google OAuth, Telegram, Cloudflare) | Tunda sampai ada model yang layak |

## 5. Hal yang terbuka

- Daftar lengkap ada di `docs/open-issues.md`.
- Yang paling berpengaruh:
  - OI-44: data harian;
  - OI-47: aturan keluar;
  - OI-37 dan OI-02: delisting;
  - OI-39: kalibrasi probabilitas;
  - OI-40: hanya satu kondisi pasar;
  - OI-41: AMMN;
  - OI-46: data indeks IHSG.

## 6. Paket data

`idx-data-20261129T104832Z-71197a.tar.gz` (43 MB, dikirim di chat) berisi:
- dump PostgreSQL 16 beserta manifest dan hasil uji restore;
- arsip mentah;
- registri model dan laporan backtest.

Cara restore ada di `README.txt` di dalam paket. Paket ini berisi data vendor EODHD: hanya
untuk pemakaian pribadi, jangan disebarkan.
