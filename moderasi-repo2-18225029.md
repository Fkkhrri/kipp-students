# Ringkasan Moderasi & Audit Perbaikan UAS — II2100 KIPP (`C-C01`, `LP04`, & Artefak TAIDA)

- **Nama Mahasiswa:** Fakhri Athallah Dwi Andeo
- **NIM:** `18225029`
- **Tim / Peran:** Tim 07 (`tim-07`) — Ketua Tim / *Team Leader & Coordinator (`L/C`)*
- **Repositori Proyek Resmi:** `https://github.com/azral1962/kipp-triune-academic-commons`
- **Pull Request & Commit Individual Utama:**
  - [PR #16](https://github.com/azral1962/kipp-triune-academic-commons/pull/16) (`Merged` ke `main` oleh `azral1962` pada 7 Desember 2026, commit merge `c43eeefa72d0c5c6ca66a62626536b36d770d8e2`)
  - Commit `14e0534b6059b36a86642160494c2ff488781afb` (5 Des 2026, author `Fkkhrri`): `feat(C-C01): lengkapi studi kasus 04.04.01 (integrasi Tim 07+08) dan learning path Tema 04`
  - Commit `592636866c0e9b5c8808598b1d4906689159456f` (6 Des 2026, author `Fkkhrri`): `docs(C-C01): tindaklanjuti review Tim 08 (durasi learning path, tautan P-C02, log peer review)`
- **Repositori Portfolio & Artefak TAIDA:** `https://github.com/Fkkhrri/kipp-students` (commit awal `7a26aa1`, revisi pada branch `rev/audit-kipp-18225029`)

> **Pernyataan Integritas Akademik:** Dokumen ini memisahkan secara ketat kontribusi individual `18225029` dari kontribusi anggota Tim 07 dan Tim 08 lainnya, tidak mengarang hasil uji eksternal atau komentar review fiktif, dan mencatat secara jujur seluruh celah yang masih ada.

---

## 1. Pemisahan Ketat Atribusi Kontribusi

### A. Kontribusi Individual `18225029` (`Fkkhrri`)
1. **Studi Kasus `04.04.01` (`C-C01`):** Penulis utama `topics/04-coding-data/04-case-studies/04-04-01-c-c01.qmd` pada [PR #16](https://github.com/azral1962/kipp-triune-academic-commons/pull/16) (PUDAL Putaran 1 & 2, 6 `assert`, `150 → 142` baris unik, `r = 0.727` non-kausal, pemisahan *Ruang Integrasi Kontribusi Tim 08*, dan tindak lanjut 2 review Tim 08 pada commit `59263686`).
2. **Learning Path Tema 04 (`LP04`):** Pembaruan `learning-paths/04-coding-data.qmd` pada PR `#16` (pemisahan jalur Tim 07 vs jalur lanjutan Tim 08, penyelarasan total durasi `±4–4,5 jam`, dan integrasi rubrik reproduksibilitas).
3. **Dokumentasi Portfolio & Artefak TAIDA (`kipp-students`):** Penulis `portfolio/UAS/index.qmd`, `01`–`04`, `paper-taida.qmd`, dan `slide-taida.qmd`.

### B. Kontribusi Rekan Lain (TIDAK Diklaim sebagai Kontribusi Individual `18225029`)
- **Azka Fathiyya Haryadi (`18225041`, `@satepadanh`, Tim 07):** Co-author `C-C01` dan pengunggah grafik `visuals/04_04_01_korelasi_akademik.png` melalui [PR #17](https://github.com/azral1962/kipp-triune-academic-commons/pull/17).
- **Anggota Tim 07 Lainnya:** Ragawa Bhramastya Aquila S (`18225037`, `04.01.01`/`K-C01`), Maximillian Jose Andreas A (`18225023`, `04.02.01`/`S-C01`), Muhammad Nabil Aizar Ramadhan (`18225087`, `04.03.01`/`P-C01`).
- **Kolaborator Tim 08:** Eka Suci Ramadhani (`18225063`) & Muhammad Faisal Ramadhan (`18225085`) — penyusun `K-C02`, `S-C02`, `P-C02`, hitung ulang independen (`r = 0.727`, `SHA-256: 6270a9d9…e66ffbf`), dan konten integrasi Tim 08.
- **Reviewer Lintas Tim (Tim 08):** Ariya Nanda Harimawan (`18225089`, `@SG22Ariya`) & Tio Christian Doly Silitonga (`18225057`, `@YooFromLV`) pada PR `#16`.

---

## 2. Pemetaan Bukti Proyek Tertulis terhadap Rubrik Skor 4 (`P1–P5`)

| Kriteria (Bobot) | Lokasi File / PR / Commit | Kutipan Bukti Individual (`18225029`) | Celah Menuju Skor 4 (Diakui Jujur) |
|---|---|---|---|
| **P1 — Audiens & tujuan** *(18,75%)* | `learning-paths/04-coding-data.qmd` (`14e0534b`, `59263686`, `c43eeefa`); `portfolio/UAS/paper-taida.qmd`; `portfolio/UAS/01-penugasan-kontribusi.qmd` | Membedakan progresi dua tahap khalayak di `LP04`: *"setelah dataset dibersihkan hingga `142` mahasiswa unik (`04.01.01` → `04.02.01` → `04.03.01`), peserta beralih dari pertanyaan 'apakah datanya bersih?' ke 'apakah kesimpulannya boleh dipercaya dan dapat diulang orang lain?'"*; menyelaraskan durasi total `±4–4,5 jam` pasca-saran reviewer; memetakan profil & *objection handling* mahasiswa pengguna Python di `paper-taida.qmd`. | Respons aktual dari **pengguna eksternal di luar Tim 07–08** belum terdokumentasi (dinyatakan eksplisit pada `LP04` baris 67: menunggu *user test* min. 2 pengguna eksternal). |
| **P2 — Makna, struktur & bukti** *(25%)* | `topics/04-coding-data/04-case-studies/04-04-01-c-c01.qmd` & `learning-paths/04-coding-data.qmd` (`c43eeefa`); `portfolio/UAS/paper-taida.qmd` | Menjelaskan PUDAL Putaran 1 vs Putaran 2 (`150 → 142` mahasiswa unik, **6 `assert`**, `0` duplikat, `0` `NaN`, `0` anomali domain, **`r = 0.727`**), rubrik sensitivitas (`imputasi n = 142` vs `eksklusi n = 126` vs `complete-case n = 108`, Pearson vs Spearman), dan batas interpretasi ketat: *"korelasi tidak ditulis sebagai kausalitas, mengutip penurunan koefisien jam belajar pada regresi berganda, dan menyebut batas data sintetis"*. | Terpenuhi kuat; ketidaksinkronan minor pada frasa kecepatan di `slide-taida.qmd` & `03-showcase.qmd` telah diperbaiki pada revisi ini. |
| **P3 — Mendengarkan, dialog & adaptasi tertulis** *(25%)* | Commit `59263686` (`docs(C-C01): tindaklanjuti review Tim 08...`) pada [PR #16](https://github.com/azral1962/kipp-triune-academic-commons/pull/16); `04-04-01-c-c01.qmd` (log *Temuan dan revisi* poin 1–3); `learning-paths/04-coding-data.qmd` (bagian *Bukti penggunaan*) | Menindaklanjuti secara rinci per poin dua review Tim 08 (6 Des 2026): (1) saran Ariya (`18225089`) → menyelaraskan durasi `LP04` menjadi `Total ±4–4,5 jam (2,5–3 jam + ±1,5 jam)`; (2) saran Tio (`18225057`) → memverifikasi dan menautkan seluruh referensi relatif Tim 08 termasuk `../03-ai-prompts/04-03-02-p-c02.qmd`, lalu mencatat log revisi per poin. | Tindak lanjut dilakukan lewat commit `59263686` dan log `.qmd`, **belum** disertai komentar balasan langsung dari `@Fkkhrri` pada utas komentar GitHub PR `#16` yang menandai reviewer satu per satu. |
| **P4 — Partisipasi & tindak lanjut** *(18,75%)* | Deskripsi [PR #16](https://github.com/azral1962/kipp-triune-academic-commons/pull/16); `04-04-01-c-c01.qmd` (*Ruang Integrasi Kontribusi Tim 08*); `learning-paths/04-coding-data.qmd` (Rubrik 100 poin + *peer check*); keterkaitan [PR #17](https://github.com/azral1962/kipp-triune-academic-commons/pull/17) | Memisahkan dependensi PR per anggota Tim 07 (`04.01.01`, `04.02.01`, `04.03.01`, visual `04.04.01` di PR `#17`) dan merancang *Ruang Integrasi Kontribusi Tim 08* bebas konflik di `C-C01` + jalur lanjutan & mekanisme pertukaran notebook (*peer check*) di `LP04`. | Atribusi batas kerja dengan co-author `18225041` (PR `#17`) dan Tim 08 kini dipertegas eksplisit pada Bagian 1 dokumen moderasi ini. |
| **P5 — Akuntabilitas komunikasi** *(12,5%)* | Commit `59263686` (`PR #16`); `04-04-01-c-c01.qmd` (`status: draft`, `ai_usage`, *Peer review*); `learning-paths/04-coding-data.qmd` (*Bukti penggunaan*); `portfolio/UAS/02-review-dan-uji.qmd` | Memperbaiki 2 kekeliruan nyata (durasi tidak selaras dan tautan `04-03-02-p-c02.qmd` belum berupa *hyperlink* relatif valid); menjaga status secara jujur tetap **`status: draft`** sampai uji eksternal selesai; mencatat 100% dataset sintetis, peran & audit AI, `check_artifacts.py`/`check_portal.py` PASS, dan kecocokan `SHA-256: 6270a9d9…e66ffbf`. | **Celah nyata:** uji pengguna eksternal di luar Tim 07–08 belum terlaksana. Dokumentasi di `portfolio/UAS/02-review-dan-uji.qmd` telah diselaraskan agar tidak mencampuradukkan validasi silang Tim 08 dengan uji pengguna eksternal. |

---

## 3. Ringkasan Perbaikan Artefak TAIDA (Slide `3,60 → 4,00` & Sinkronisasi Paper)

Seluruh perubahan berikut diterapkan di repositori `kipp-students` (branch `rev/audit-kipp-18225029`) dan lolos render Quarto (`quarto render`):

1. **Slide TAIDA (`portfolio/UAS/slide-taida.qmd`) — Hanya 2 Tahap Diperbaiki:**
   - **Slide 5 (`Desire`, 3 → 4):** Menghapus klaim yang belum diukur (*"tanpa memperlambat kerja"* pada *speaker notes*); menggantinya dengan pernyataan proporsional yang jujur menyatakan dampak kecepatan **belum diukur secara empiris**, menonjolkan nilai terbukti (`150 → 142` baris unik, 6 `assert`, `P-C02`, batas asosiasi non-kausal `r = 0.727`, *Approved* Tim 08 PR `#16`), serta memaparkan ***trade-off* jujur** (tambahan waktu verifikasi awal di depan vs pencegahan *silent error* & *rework*).
   - **Slide 6 (`Action`, 3 → 4):** Menambahkan **pemicu spesifik** (*tepat setelah `read_csv()` sebelum statistik/model*), **durasi realistis** (`±10–15 menit` untuk 3 pemeriksaan awal: `~3–5 mnt`, `~4–5 mnt`, `~3–5 mnt`, selaras dengan durasi penuh Learning Path `±4–4,5 jam`), **output yang dapat diperiksa** (log `[PASS]` `assert`, tabel sebelum–sesudah, catatan batas non-kausal), dan **jalur respons/umpan balik** (*Checklist Verifikasi `04.04.01`* atau GitHub Issue/komentar PR `#16`).
2. **Sinkronisasi Penuh dengan Paper TAIDA (`portfolio/UAS/paper-taida.qmd`) & Showcase (`portfolio/UAS/03-showcase.qmd`):**
   - Seluruh angka (`150 → 142`, 6 `assert`, `r = 0.727`, `±10–15 menit` pemeriksaan awal, `±4–4,5 jam` Learning Path penuh), pengakuan jujur bahwa dampak kecepatan belum diukur secara empiris, serta jalur umpan balik diselaraskan 100% di `slide-taida.qmd`, `paper-taida.qmd`, dan `03-showcase.qmd` (plus perbaikan typo `menduplikasi` → `mendeduplikasi` di `paper-taida.qmd`).
3. **Sinkronisasi Kejujuran Batas Uji (`portfolio/UAS/02-review-dan-uji.qmd`):**
   - Membedakan secara eksplisit antara validasi silang & review lintas-tim Tim 08 (sudah terlaksana, `SHA-256` cocok, `check_artifacts.py`/`check_portal.py` PASS) dan uji pengguna eksternal di luar Tim 07–08 (belum terlaksana, konsisten dengan `status: draft` di `C-C01`).
