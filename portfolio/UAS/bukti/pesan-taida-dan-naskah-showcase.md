# Pesan TAIDA dan Naskah Showcase (`P-R02` — Tim 04)

**Penanggung jawab:** Tristan Anthony Wijaya (18225045) — Tim 04 (*AI for Literature Research*)  
**Materi terkait:** [paper-pesan-taida.qmd](paper/paper-pesan-taida.qmd) ([.docx](paper/Paper_Pesan_TAIDA_Masalah_Akademik.docx)) · [slide-pesan-taida.qmd](slide/slide-pesan-taida.qmd) ([.pptx](slide/Slide_Pesan_TAIDA_Masalah_Akademik.pptx)) · [slide-tim04-pr02.qmd](slide/slide-tim04-pr02.qmd) ([.pptx](slide/KIPP_Tim04_PR02_Presentasi.pptx))

---

## 1. Peta Arsitektur Alur `P-R02`, Strategi TAIDA, dan Triune Intelligence

![Arsitektur Alur P-R02, TAIDA, dan Triune Intelligence](visual/diagram-alur-pr02-taida-triune.png)

## 2. Pemetaan Tiga Problem ke Lima Unsur TAIDA

Berdasarkan arahan perkuliahan dan kondisi repositori saat ini, pesan TAIDA dirancang untuk menjawab tiga masalah secara berurutan:

- **A. Problem yang penting — AI dipakai tanpa verifikasi sumber:** Keluaran AI terdengar meyakinkan tetapi bisa menyelipkan klaim kausal berlebihan, *research gap* palsu, atau penyamaan konstruk lintas studi.
- **B. Problem akademik — Sintesis literatur dan isu atensi/prokrastinasi:** Mahasiswa sering berhenti pada ringkasan per artikel (seperti keluhan pada wawancara `R1–R3`), sementara studi primer di `C-R01` menunjukkan kaitan video pendek dengan kontrol perhatian dan prokrastinasi (Xie dkk. 2023: $r = -0,23$ dan $r = 0,17$; Wang dkk. 2026: $r = -0,450$ — seluruhnya korelasional potong lintang, bukan bukti sebab-akibat).
- **C. Problem kontribusi — Artefak ada, keterlibatan belum merata:** Banyak artefak masih `draft` menunggu *peer review* lintas tim dan uji pengguna, sementara ajakan yang hanya berupa daftar tautan tidak menggerakkan penerima untuk mencoba langkah pertama.

| Unsur TAIDA | Fungsi dalam Pesan | Penerapan Konkret pada Kasus `P-R02` |
|---|---|---|
| **T — Target** | Menentukan siapa penerima, perilaku yang diharapkan, dan ukuran keberhasilannya. | Mahasiswa S1 di luar Tim 03–04 (termasuk mitra reviewer Tim 05); mampu menyusun sintesis 2 paper dengan lokasi bukti tiap klaim dan menuliskan minimal 1 masukan di `PR #67`. |
| **A — Attention** | Mengangkat masalah nyata yang langsung dikenali tanpa menakut-nakuti. | Lima paper sudah selesai dibaca, tetapi draf tinjauan pustaka masih berupa lima ringkasan terpisah yang belum menjawab pertanyaan penelitian. |
| **I — Interest** | Menunjukkan relevansi cara kerja artefak terhadap masalah penerima. | `P-R02 v0.3` memetakan matriks perbandingan lintas desain (membedakan EEG, survei potong lintang, eksperimen, dan longitudinal) sehingga jelas mana yang sebanding dan mana yang tidak. |
| **D — Desire** | Menawarkan manfaat realistis disertai batas bukti secara jujur. | Menghasilkan draf sintesis yang bisa dicek baris demi baris; pada uji terpisah internal satu model, skor `P-R02` adalah `12/12` vs baseline `9/12` (tetap perlu dinilai ulang penguji luar). |
| **A — Action** | Menetapkan satu langkah kecil berdurasi jelas dan saluran umpan balik. | Uji 15 menit memakai 2 paper pilihan, centang *checklist* verifikasi manusia, lalu tulis 1 komentar masukan di [PR #67](https://github.com/azral1962/kipp-triune-academic-commons/pull/67). |

---

## 3. Dua Pesan TAIDA Siap Pakai (Operasional ke GitHub & Forum Tim)

### Pesan 1 — Ajakan *Peer Review* untuk Mitra Tim 05 (PR `#67`)

> Halo teman-teman Tim 05, sesuai pasangan review di `governance/team-roster.csv`, kami dari Tim 04 izin meminta bantuan *peer review* untuk artefak **`P-R02 — Literature Comparison and Synthesis`** (`02.03.02`) di PR `#67` (<https://github.com/azral1962/kipp-triune-academic-commons/pull/67>).
>
> Banyak mahasiswa sudah meringkas 5 paper tetapi drafnya masih terpisah dan rawan mencampur angka antar-desain yang tidak sebanding (misalnya survei vs EEG). `P-R02 v0.3` menyusun matriks perbandingan, sintesis berjejak lokasi bukti, dan *checklist* cek manusia. Pada uji terpisah internal satu model oleh kami sendiri, skornya `12/12` vs baseline `9/12` pada dua skenario normal—karena itu masih perlu penilaian kritis dari tim lain.
>
> Boleh bantu luangkan ~15 menit di PR `#67` untuk cek satu skenario (`U1`/`U2`/`U3`) dan beri minimal 1 masukan perbaikan sesuai `templates/peer-review.md`? Sebagai timbal balik atau referensi, review kami untuk Tim 03 di PR `#66` dan `#40` sudah kami dokumentasikan rapi. Terima kasih banyak!

### Pesan 2 — Ajakan Uji Pengguna Eksternal 15 Menit (`U01`/`U02`, Luar Tim 03–04)

> Sudah baca beberapa paper untuk tugas kuliah, tapi paragraf tinjauan pustaka masih berupa ringkasan satu per satu?
>
> Saya Tristan dari Tim 04 sedang menguji prompt **`P-R02` (`02.03.02`)** yang membantu membandingkan minimal dua paper lewat matriks dan sintesis yang menempelkan lokasi bagian/tabel di tiap klaim, tanpa menyimpulkan sebab-akibat dari survei korelasional. Pada uji internal kami skornya `12/12` dibanding prompt biasa `9/12`, tapi hasil ini baru dari satu model di tim sendiri sehingga butuh diuji langsung oleh pengguna lain.
>
> Mau coba 15 menit sebagai penguji anonim (`U01`/`U02`)? Buka berkas `topics/02-literature-research/03-ai-prompts/02-03-02-p-r02.qmd`, tempel 2 paper pilihanmu ke kartu masukan, jalankan *checklist* verifikasinya, lalu beri tahu satu bagian yang paling membingungkan atau perlu diperbaiki (boleh lewat komentar PR `#67` atau catatan singkat).

---

## 4. Checklist Evaluasi Pesan (6 Kriteria dari Makalah TAIDA)

1. **Ketepatan sasaran:** Penerima dan hasil belajar yang diharapkan disebut jelas.
2. **Relevansi masalah:** Masalah dikenali mahasiswa dan tidak mengarang krisis.
3. **Kejujuran klaim:** Setiap angka (`12/12`, `9/12`, korelasi sumber primer) tertelusur dan batas pengujian internal dinyatakan eksplisit.
4. **Beban kognitif:** Satu gagasan utama per pesan, ringkas, tidak menumpuk jargon.
5. **Kejelasan tindakan:** Ada satu langkah berdurasi ~15 menit dan saluran umpan balik yang jelas (`PR #67`).
6. **Etika:** Bebas tekanan, tidak menakut-nakuti, dan tidak menyulap data korelasional menjadi klaim kausal.

---

## 5. Rencana Alur Penyajian Showcase 5 Menit (Sinkron 9 Slide Ringkas)

1. **Menit 0:00–0:55 (Slide 1–2 · Pembuka & Tiga Problem):** Nyatakan tesis inti (*menggerakkan kontribusi tanpa melebihi bukti*) dan petakan 3 problem dalam satu layar.
2. **Menit 0:55–2:15 (Slide 3–4 · Kerangka TAIDA, Target & Attention):** Tunjukkan dua segmen target (`Tim 05` & mahasiswa luar Tim 03–04), tiga indikator berhasil, serta *hook* masalah lima ringkasan terpisah.
3. **Menit 2:15–3:45 (Slide 5–6 · Interest, Desire & Pesan TAIDA):** Perlihatkan matriks `P-R02 v0.3` (`12/12` vs `9/12`), sebut batas 1 model + status `draft`, lalu bandingkan pesan pasif vs pesan TAIDA ~20 detik.
4. **Menit 3:45–5:00 (Slide 7–9 · Arsitektur Triune, Action 15 Menit & Penutup):** Tampilkan batas peran II–CI–AI (`diagram-alur-pr02-taida-triune.png`), 6 cek kriteria pesan, dan tutup dengan aksi 15 menit menuju komentar di [PR #67](https://github.com/azral1962/kipp-triune-academic-commons/pull/67).
