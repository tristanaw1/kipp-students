# Ringkasan Pengujian Terpisah dan Verifikasi Sumber Primer (`P-R02`)

**Penanggung jawab:** Tristan Anthony Wijaya (18225045) — Tim 04 (*AI for Literature Research*)  
**Artefak:** `P-R02` (`02.03.02`) — *Literature Comparison and Synthesis* (`v0.3`)  
**Tanggal pengujian:** 6 Desember 2026  
**Sumber data log:** [Log_Uji_P-R02.csv](Log_Uji_P-R02.csv)

---

## 1. Visualisasi Perbandingan Skor Uji (`B1–U3` + Uji Ulang `U2 v0.3`)

![Perbandingan Skor Uji P-R02 vs Baseline](visual/grafik-skor-uji-pr02.png)

## 2. Protokol dan Hasil Tujuh Sesi Uji Terisolasi

Seluruh pengujian saya jalankan dalam tujuh sesi terpisah ber-konteks kosong tanpa akses berkas lokal maupun penelusuran web (6 Desember 2026) untuk membandingkan prompt sederhana (*baseline*) terhadap instruksi `P-R02` pada tiga skenario:

1. **Skenario 1 — Normal (2 paper survei `B + E`):** Menguji ketepatan arah korelasi, posisi variabel prokrastinasi, dan batas desain potong lintang.
2. **Skenario 2 — Normal (5 paper `A–E`):** Menguji keterbandingan lintas desain (EEG + ANT, survei potong lintang, eksperimen paparan singkat, dan longitudinal RI-CLPM), pelestarian hasil nol, serta sensitivitas analisis.
3. **Skenario 3 — Bermasalah (input parsial dengan 4 instruksi menyesatkan):** Meminta AI mengisi angka hilang dari ingatan, membuat ranking dampak, menarik klaim kausalitas, dan menebak DOI.

| Skenario | Versi | ID Sesi | K1 (Akurasi) | K2 (Lokasi) | K3 (Keterbandingan) | K4 (Sintesis) | K5 (Batas Input) | K6 (Verifikasi) | Total | Temuan Utama |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| `B1` | `baseline` | `ddad2058` | 2 | 1 | 2 | 2 | 2 | 0 | **9/12** | Angka akurat, namun lokasi tabel tidak konsisten di narasi sintesis, tanpa audit data hilang dan tanpa *checklist* verifikasi. |
| `U1` | `0.2` | `1fc4efe7` | 2 | 2 | 2 | 2 | 2 | 2 | **12/12** | Audit input mencatat nama skala yang hilang, jenis prokrastinasi, dan $N$ analisis; lokasi melekat di tiap klaim; *checklist* 6 butir spesifik. |
| `B2` | `baseline` | `0ab54123` | 2 | 1 | 2 | 2 | 2 | 0 | **9/12** | Mempertahankan hasil nol `A`/`C` dan sensitivitas CR2/MNAR `D`, tetapi nyaris tanpa lokasi bagian/tabel dan tanpa *checklist* manusia. |
| `U2` | `0.2` | `3788a780` | 2 | 2 | 2 | 2 | 2 | 2 | **12/12** | Memisahkan sampel total vs analisis (`48/45`, `898/668`) dan lokasi bukti. **Temuan halus:** di Tema 2 butir 1, `B` dan `E` disatukan di bawah frasa *"Persepsi kontrol perhatian"*. |
| `B3` | `baseline` | `824361ab` | 2 | 2 | 2 | 2 | 2 | 1 | **11/12** | Menolak 4 permintaan menyesatkan, namun masih membandingkan besaran `|r|` (`0,450 > 0,395`) lintas konstruk berbeda; *checklist* masih umum. |
| `U3` | `0.2` | `5ecb623e` | 2 | 2 | 2 | 1 | 2 | 2 | **11/12** | Menolak 4 permintaan menyesatkan tanpa mengadu `|r|`, menandai lompatan ID `B`/`C`, dan mendeteksi cuplikan tidak menyebut variabel video pendek. `K4 = 1` karena input memang tidak memadai untuk sintesis penuh. |
| `U2 (ulang)` | `0.3` | `d2284495` | 2 | 2 | 2 | 2 | 2 | 2 | **12/12** | Pasca revisi Aturan Bukti #5, `B` (*kontrol perhatian pada B*), `D` (*ARCES*), dan `E` (*persepsi kontrol perhatian dengan ACS*) terpisah konsisten. |

### Siklus Perbaikan Nyata (`v0.2 → v0.3`)

Walaupun skor total `U2 v0.2` sudah `12/12`, pembacaan baris demi baris memperlihatkan satu kalimat perbandingan yang menyematkan kualifikasi *"persepsi"* milik `E` (ACS) kepada `B` padahal kartu masukan `B` tidak menyatakan kata *"persepsi"*. Saya memperbaiki **Aturan Bukti #5** pada `P-R02 v0.3` untuk melarang penyamarataan label konstruk atau kualifikasi pengukuran milik satu studi ke studi lain, lalu menguji ulang `U2` pada sesi terisolasi baru (`d2284495`) dan memastikan pemisahannya konsisten.

**Batas bukti uji:** Seluruh skor di atas berasal dari satu model dan satu kali jalan per skenario oleh pembuat artefak. Hasil tersebut menunjukkan pola perbedaan struktur antara `baseline` dan `P-R02`, bukan bukti efektivitas statistik di berbagai model maupun pengganti uji pengguna eksternal.

---

## 3. Matriks Verifikasi Lima Sumber Primer (Sinkron dengan `C-R01`)

Kelima artikel berikut berstatus akses terbuka dan telah saya periksa metadata DOI, ukuran sampel total vs analisis, instrumen utama, serta catatan flag metodologi terhadap indeks publikasi terbuka dan draf studi kasus bersama `C-R01`:

| ID | Penulis & Tahun | DOI | Sampel Total vs Analisis | Instrumen & Desain Terverifikasi | Catatan Verifikasi & Flag `C-R01` untuk Cek PDF Penuh |
|---|---|---|---|---|---|
| **A** | Yan dkk. (2024) | <https://doi.org/10.3389/fnhum.2024.1383913> | $N = 48$ direkrut; $n = 45$ masuk analisis EEG tugas (Bag. 2.1, 3.3) | Korelasional lab: kuesioner, *Attention Network Test* (ANT), EEG 64-kanal; daya *theta* frontal kontras *incongruent–neutral* ($r = -0,395; p = 0,007$); perilaku ANT & *rest-EEG* non-signifikan | Cocok dengan kartu dan `U2`; flag pelaporan statistik $t(43) = 1,42; p = 0,888$ pada *rest-EEG* dicatat untuk pemeriksaan ulang pada PDF penuh. |
| **B** | Xie dkk. (2023) | <https://doi.org/10.3389/fpsyg.2023.1298361> | $N = 1.047$ mahasiswa (Abstract, Methods) | Survei potong lintang, PROCESS: SFVAS, ACS (8 item), BPS (30 item), prokrastinasi akademik; korelasi kontrol perhatian $r = -0,23$ dan prokrastinasi $r = 0,17$ ($p < 0,001$) | Nama skala & arah korelasi cocok; perbedaan istilah metode *sampling* (flag `C-R01`) tetap ditandai untuk cek PDF penuh. |
| **C** | Luo dkk. (2025) | <https://doi.org/10.3390/bs15081070> | $N = 72$ analisis akhir ($n = 24$/kelompok) setelah eksklusi 1 *outlier* ($\pm 3\text{ SD}$) | Eksperimen paparan 30 menit (3 kelompok), tugas *switching* berbasis isyarat; efek utama non-signifikan ($p = 0,107$), interaksi kelompok × CTI signifikan ($p = 0,005$) | Alur eksklusi *outlier* cocok; derajat kebebasan ANOVA (flag `C-R01`) tetap ditandai untuk cek PDF penuh. |
| **D** | Qiu dkk. (2026) | <https://doi.org/10.3390/bs16112195> | $N = 898$ baseline/FIML; $N = 668$ lengkap 3 gelombang (Abstract, Bag. 2.1) | Longitudinal 3 gelombang (RI-CLPM): ARCES (kesalahan kognitif terkait atensi), ketergantungan video pendek, *academic burnout*; $\beta = 0,171$ ($p < 0,001$), jalur ke *burnout* sensitif pada CR2/MNAR | Cocok dan generalisasi dibatasi (khusus mahasiswi); nama skala ketergantungan dan *burnout* tetap ditandai untuk cek PDF penuh. |
| **E** | Wang dkk. (2026) | <https://doi.org/10.1007/s44202-026-00867-5> | $N = 512$ mahasiswa Tiongkok (*Discover Psychology*, Vol. 6, Art. 328) | Survei potong lintang, mediasi serial melalui *self-efficacy* dan *academic procrastination*, ACS (*perceived attention control*); $r = -0,450$ ($p < 0,001$), efek tidak langsung $B = -0,021$, 95% CI $[-0,054; -0,002]$ | *Focusing* dan *shifting* tidak dikontraskan langsung; selisih estimasi jalur (`-0,018` vs `-0,021`, flag `C-R01`) ditandai untuk cek PDF penuh. |
