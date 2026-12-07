# Log Integritas AI, Audit Etika, dan Kepatuhan Quality Gate (`P-R02`)

**Penanggung jawab:** Tristan Anthony Wijaya (18225045) — Tim 04  
**Acuan standar:** `QUALITY_GATE.md` (repo Triune) dan kerangka *Traffic-Light Risk AI* (konsisten dengan dokumentasi Minggu 14 portfolio saya)

---

## 1. Matriks Lampu Lalu Lintas Risiko AI pada Pengerjaan UAS

| Tingkat Risiko | Sub-Tugas dalam Proyek `P-R02` & Portfolio UAS | Keputusan Kewenangan AI & Pengawasan Manusia |
|---|---|---|
| **Hijau (Risiko Rendah)** | Perapihan format tabel Markdown/QMD, pembuatan skrip visualisasi `matplotlib` dari data CSV terverifikasi (`Log_Uji_P-R02.csv`), pemeriksaan ejaan, dan pengecekan tautan relatif lokal. | AI membantu pengolahan format dan kode visual. Saya memeriksa langsung seluruh angka hasil grafik dan keluaran *render* Quarto terhadap sumber data asli. |
| **Kuning (Risiko Sedang)** | Penyusunan draf awal prompt `P-R02 v0.1–v0.2`, variasi kartu uji, draf awal bahan presentasi/makalah TAIDA, serta pemetaan struktur review `LP-02`/`K-R01`. | AI dibatasi sebagai **kopilot**. Setiap angka statistik ($N$, $r$, $\beta$, $p$, 95% CI), DOI, nomor baris temuan pada PR `#66`/`#40`, serta klaim batas desain wajib saya verifikasi ulang. Keluaran `U2 v0.2` yang menyamaratakan label konstruk antarstudi ditolak dan menjadi dasar revisi `v0.3`. |
| **Merah (Risiko Tinggi / Dilarang)** | 1. Mengarang hasil *peer review* masuk dari Tim 05 atau menyimulasikan uji pengguna eksternal (`U01`/`U02`).<br>2. Mengubah status artefak `P-R02` dari `draft` menjadi `reviewed` tanpa bukti review lintas tim.<br>3. Mengunggah data pribadi responden wawancara (`R1–R3`), kredensial/token, atau PDF berhak cipta ke repositori publik. | **0% fabrikasi AI.** Bagian yang belum terjadi di dunia nyata dibiarkan berstatus terbuka (`draft` / menunggu pelaksanaan) sesuai fakta di GitHub (`PR #67`). |

---

## 2. Rincian Alat AI, Tujuan, dan Keputusan Verifikasi

| Alat AI | Tujuan Penggunaan | Bagian yang Dipakai | Bagian yang Ditolak / Diperbaiki Manusia |
|---|---|---|---|
| **ChatGPT** | Penyusunan draf awal `P-R02 v0.1–v0.2`, kerangka 3 skenario uji, dan contoh demonstrasi awal. | Kerangka prosedur `A–F`, format kartu masukan ber-ID, dan daftar awal kriteria `K1–K6`. | Status awal contoh demonstratif ditandai tegas sebagai demonstrasi internal, bukan uji independen; draf kemudian disinkronkan ulang ke `C-R01` dan diperbarui ke `v0.3`. |
| **Gemini** | Eksekusi 7 sesi uji terpisah (`B1–U3` + uji ulang `U2 v0.3`) tanpa akses berkas/web, cek metadata 5 DOI pada indeks terbuka, penyusunan bahan TAIDA, dan validasi Quarto. | Log skor `K1–K6` pada `Log_Uji_P-R02.csv`, konfirmasi nama skala (`SFVAS`, `ACS`, `BPS`, `ARCES`), draf visual & dokumen portfolio. | Keluaran `U2 v0.2` yang mengelompokkan studi `B` di bawah frasa *"Persepsi kontrol perhatian"* milik `E` ditolak; Aturan Bukti #5 diperketat pada `v0.3` dan diuji ulang di sesi `d2284495`. Daftar pustaka klasik makalah TAIDA tetap ditandai sebagai rujukan konseptual yang perlu cek halaman edisi cetak. |

---

## 3. Audit Kepatuhan `QUALITY_GATE.md` (Status Jujur)

| Butir `QUALITY_GATE.md` | Status di `P-R02` (`PR #67`) | Bukti / Catatan Verifikasi |
|---|---|---|
| Identitas, penulis, tujuan, dan target pengguna jelas | **Terpenuhi** | Tercantum pada front matter YAML dan Bagian *Tujuan, pengguna, dan batasan* `02-03-02-p-r02.qmd`. |
| Definisi atau klaim dapat diverifikasi ke sumber yang ada | **Terpenuhi (sejauh indeks terbuka & `C-R01`)** | 5 DOI akses terbuka diperiksa; flag `t(43)` Yan, *sampling* Xie, *df* Luo, dan `-0,018` vs `-0,021` Wang dicatat eksplisit untuk cek PDF penuh. |
| Contoh input-output / demonstrasi diuji pada kondisi nyata | **Terpenuhi (uji terpisah internal)** | 7 sesi uji terisolasi (`B1–U3` + `U2 v0.3`) terdokumentasi di [Log_Uji_P-R02.csv](Log_Uji_P-R02.csv). |
| Hasil AI dicek manusia; penggunaan AI & batasannya dinyatakan | **Terpenuhi** | Dinyatakan pada `ai_usage` YAML, bagian *Catatan penggunaan AI dan etika*, serta dokumen log ini. |
| Tidak ada informasi sensitif, karya tanpa izin, atau API key | **Terpenuhi** | Kelima paper berakses terbuka (Frontiers, MDPI, Springer Open/Discover); responden wawancara memakai kode anonim (`R1–R3`); tidak ada PDF berhak cipta, kredensial, atau data pribadi. |
| Reviewer dari tim lain memberi minimal satu umpan balik yang ditindaklanjuti | **Menunggu review masuk (sudah melakukan review keluar)** | Saya telah meninjau PR Tim 03 (`#66` & `#40`); review masuk dari Tim 05 pada `PR #67` masih ditunggu. |
| Petunjuk penggunaan dan latihan/asesmen tersedia | **Terpenuhi** | Tersedia bagian *Cara menggunakan*, kartu input reproduksibel, dan *Latihan dan asesmen pengguna*. |
| Pengguna uji (bukan pencipta) mencoba dan memberi umpan balik | **Belum selesai** | Masih menunggu uji pengguna eksternal (`U01`/`U02`) luar Tim 03–04. |
| Status diubah menjadi `reviewed` hanya setelah bukti review dicatat | **Terjaga (`draft`)** | Status pada `02-03-02-p-r02.qmd` sengaja tetap `draft`. |
