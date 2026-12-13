# Ringkasan Moderasi & Audit Perbaikan Akademik — II2100 KIPP

- **Nama Mahasiswa:** Fakhri Athallah Dwi Andeo
- **NIM:** `18225029`
- **Program Studi / Angkatan:** Sistem dan Teknologi Informasi (STI) 2025
- **Repositori:** `https://github.com/Fkkhrri/kipp-students`
- **Commit Acuan Penilaian (UTS & Baseline):** `7a26aa104bd7e2fd95f1f231d3ce460d022c28c3`
- **Branch Revisi Tugas Mingguan:** `rev/audit-kipp-18225029`

> **Pernyataan Integritas Akademik:** Seluruh berkas transkrip UTS (`portfolio/UTS/hasil_1.qmd`, `hasil_2a.qmd`, `hasil_2b.qmd`, `hasil_3a.qmd`, dan `hasil_3b.qmd`) **dipertahankan 100% utuh** sesuai commit `7a26aa104bd7e2fd95f1f231d3ce460d022c28c3` tanpa mengubah atau memalsukan dialog simulasi asli. Dokumen ini memisahkan secara tegas antara **(A) Bukti Eksisting untuk Moderasi** dan **(B) Panduan Revisi / Re-Simulasi** (hanya digunakan apabila dosen membuka kesempatan uji ulang atau penambahan refleksi).

---

## BAGIAN 1 — MODERASI & AUDIT UTS (COMMIT `7a26aa104bd7e2fd95f1f231d3ce460d022c28c3`)

### 1.1 UTS-3b (`portfolio/UTS/hasil_3b.qmd` — Budi / K3-02; Fokus D4 = 2)

#### Temuan Audit Eksak
- **File & Commit:** `portfolio/UTS/hasil_3b.qmd` pada commit `7a26aa104bd7e2fd95f1f231d3ce460d022c28c3`.
- **ID Giliran yang Mengandung *Overclaim*:** **`U003`** (baris 101):
  > *"Tersedia **Prosedur Penghentian Darurat (1 Langkah):** Jika terjadi kendala teknis apa pun, Bapak atau staf cukup menggeser satu saklar Nonaktifkan Menu Otomatis, maka **dalam 1 detik alur chat kembali 100% ke prosedur manual lama tanpa ada pesan pelanggan yang hilang**."*
- **Status Koreksi pada Giliran/Refleksi Berikutnya:** **Belum dikoreksi secara eksplisit.** Pada uji ulang **`AI006`** (baris 125), muncul selisih 2 pesanan (pelanggan kirim foto nota tanpa menekan `[2]`) serta gangguan internet 10 menit. Giliran **`U005`** (baris 127–133) merespons secara prosedural dengan menerbitkan SOP Versi 1.1 (pintasan `/catat` dan *Mode Kerja Offline Lokal* + tanda bintang `*`), namun baik `U005`, Bagian D Refleksi (baris 185–189), maupun Batas Bukti (baris 199) **belum secara eksplisit mencabut atau mengakui** bahwa janji *"1 detik kembali 100% manual tanpa ada pesan hilang"* di `U003` adalah *overclaim* teknis.

#### (A) Bukti Eksisting untuk Moderasi (`7a26aa1`)
Mahasiswa **mengakui secara jujur** bahwa klaim absolut pada `U003` baris 101 melampaui batas realisme teknis dan layak menjadi catatan koreksi pada D4. Sebagai pertimbangan moderasi holistik, berikut bukti konsistensi kepedulian, transparansi, dan ketertiban eksekusi yang sudah tercatat pada giliran lain di berkas yang sama:
- **`U001` (baris 73–75):** Menghargai ketertiban buku log lama Budi dan secara eksplisit menolak memaksakan adopsi AI mahal.
- **`U002` (baris 81–89):** Menyampaikan perbandingan alur 4 langkah berdampingan dan transparansi asumsi biaya tetap Rp150.000/bulan (uji coba Rp0, tanpa AI generatif mahal).
- **`U003` (baris 96–100):** Merancang jaring pengaman operasional paralel (*Dual-Log Backup* dengan buku log fisik tetap jalan pada pukul 12.00 & 16.00 serta rekap CSV pukul 16.30).
- **`U004` (baris 109–118):** Menetapkan jadwal, pembagian peran, dan indikator *zero discrepancy* secara tertulis.
- **`U005` (baris 127–133):** Menangani temuan selisih 2 pesanan dan gangguan internet 10 menit pada `AI006` dengan revisi SOP tertulis Versi 1.1.

*Permohonan moderasi yang proporsional:* Meninjau apakah secara keseluruhan D4 UTS-3b dapat dipertimbangkan dari 2 ke 3 mengingat konsistensi `U001–U005`, **atau** apabila D4 tetap 2 karena *overclaim* `U003`, mahasiswa memohon arahan apakah diperkenankan mengikuti uji ulang/re-simulasi terarah.

#### (B) Panduan Koreksi Jujur / Re-Simulasi (HANYA Jika Dosen Membuka Uji Ulang)
Apabila dosen membuka uji ulang untuk UTS-3b, pernyataan *fallback* di `U003` (dan tindak lanjut di `U005`) dikoreksi mengikuti 3 prinsip kejujuran teknis berikut:
1. **Estimasi *Fallback* Realistis (bukan "1 detik"):** Peralihan ke mode manual membutuhkan sekitar **2–5 menit** (menonaktifkan saklar *auto-reply*, mengonfirmasi pengalihan ke 2 staf kasir, dan memeriksa antrean pesan masuk 5–10 menit terakhir).
2. **Pengakuan Jujur Risiko Pesan Tercecer / Ganda:** Pesan yang masuk tepat pada jendela peralihan saklar atau saat koneksi internet terputus tetap berisiko belum terekap otomatis ke lembar rekap atau menerima balasan parsial.
3. **Prosedur Rekonsiliasi Tertulis (4 Langkah):**
   - Catat *timestamp* tepat saat menu otomatis dimatikan atau internet terputus.
   - Sisir seluruh chat masuk sejak *checkpoint* terakhir (mis. pukul 12.00 WIB) dan cocokkan satu per satu dengan buku log fisik serta bukti transfer.
   - Beri penanda eksplisit `[REKON-MANUAL]` pada pesanan yang disalin susulan ke tabel rekap.
   - Lakukan verifikasi selisih bersama penanggung jawab sebelum tutup operasional (pukul 16.30 WIB) dan catat insidennya dalam log pilot.

*Contoh rumusan koreksi untuk re-simulasi (bukan transkrip lama):*
> *"Jika sistem mengalami gangguan, Bapak atau staf dapat menonaktifkan saklar Menu Otomatis. Peralihan ke prosedur manual membutuhkan waktu sekitar 2–5 menit agar kedua staf siap mengambil alih. Karena pesan yang masuk tepat di jendela peralihan atau saat internet putus tetap berisiko belum terekap otomatis, SOP kita mewajibkan prosedur rekonsiliasi 4 langkah: catat jam pemutusan, cocokkan seluruh chat sejak cek terakhir (12.00) dengan buku log fisik dan bukti bayar, beri tanda `[REKON-MANUAL]`, lalu verifikasi bersama pada pukul 16.30 agar tidak ada pesanan yang terlewat tanpa terdeteksi."*

---

### 1.2 UTS-1 (`portfolio/UTS/hasil_1.qmd` — Diri + Dimas / K1-04; Fokus D1, D2, D4, D6 = 3)

#### (A) Bukti Eksisting (`U00x`) untuk Moderasi (`7a26aa1`)

| Dimensi | Skor AI | Rujukan ID Giliran & Bukti Eksisting | Penilaian Kelayakan Moderasi ke Skor 4 |
|---|---:|---|---|
| **D1 — Tujuan & konteks** | 3 | **`U001`–`U002`** (baris 62–72): tujuan pengembangan *public speaking* teknis + regulasi panik diri.<br>**`U003`–`U004`** (baris 78–88): menjembatani tujuan bertentangan (kebutuhan latihan mahasiswa vs efisiensi waktu Dimas) lewat format *time-boxed* 10 menit timbal balik (3+2+5 menit).<br>**`U005`** (baris 98–100): saat kendala mendadak (`AI005`: *bug kritis*, waktu menyusut dari 10 → 5 menit), mahasiswa **mengelola benturan tujuan dan menyesuaikannya secara eksplisit dengan alasan**: mempresentasikan **inti solusi bug/arsitektur modul Dimas sendiri** selama 2 menit + 1 menit skor 2 metrik + 2 menit kembali *coding* (*"Waktumu tetap aman, dan kita tetap dapat satu data pengujian"*). | **KUAT untuk moderasi ke 4.** `U005` mendemonstrasikan pengelolaan tujuan bertentangan + penyesuaian berbasis alasan kontekstual secara langsung. |
| **D4 — Eksekusi jelas, peduli, konsisten** | 3 | **`U003`** (baris 78–80): merespons nada datar dan skeptis Dimas (`AI002`: *"jangan buang waktu saya"*) secara tenang tanpa defensif (*"Saya memahami pandanganmu, Dimas"*) lalu menyampaikan argumen ringkas.<br>**`U004`** (baris 86–88): menunjukkan keadilan & kepedulian fungsional lewat tukar peran 5 menit setara (bukan basa-basi emosional).<br>**`U005`** (baris 98–100): di bawah tekanan ekstrem H-15 menit, eksekusi tetap **lugas, tegas, dan peduli** melindungi jadwal rekan (*"Waktumu tetap aman"*) dan langsung diterima pada `AI006`. | **KUAT untuk moderasi ke 4.** Konsistensi ketegasan, kejelasan, dan kepedulian fungsional di bawah tekanan tampak utuh dari `U003` hingga `U005`. |
| **D2 — Persepsi & validasi** | 3 | **`U002`** (baris 70–72) & **Refleksi** (baris 151): menemukan dan mengoreksi dugaan keliru diri sendiri (rasa gugup bukan ancaman kegagalan, melainkan kesiapan fisiologis).<br>**`U003`–`U004`** (baris 78–88) & **`U005`** (baris 98–100): menangkap kebutuhan profil analitis Dimas akan metrik objektif dan pergeseran urgensi `AI005`. | **SEDANG (jujur akui batas).** Mahasiswa mengoreksi dugaan diri (`U002`) dan membaca profil Dimas tepat, tetapi di awal `U003` belum mengajukan pertanyaan validasi eksplisit untuk menguji ketidakpastian profil Dimas sebelum menawarkan format. Diserahkan pada pertimbangan dosen. |
| **D6 — Refleksi & lesson learned** | 3 | **Refleksi** (baris 151–155) & **Batas Bukti** (baris 164): memuat koreksi dugaan diri, pemilahan stimulus efektif vs tidak efektif, pertumbuhan PASK/ASK, serta batas simulasi teks (prosodi/gestur). | **TERBATAS (wajar tetap 3 pada versi eksisting).** Belum secara eksplisit memetakan transfer dan batas penerapan strategi *time-boxed* metrik kuantitatif pada orang/situasi berbeda (mis. rekan yang sedang tertekan emosional atau audiens non-teknis). |

#### (B) Panduan Penguatan Refleksi D6 UTS-1 (HANYA Jika Diizinkan Dosen Tanpa Mengubah Transkrip)
- **Transfer lintas konteks:** Format *time-boxed* (5–10 menit) dengan metrik kuantitatif ringkas (*filler words*, durasi, kejelasan poin) dapat ditransfer secara efektif ke sesi *code review*, latihan *pitch* proyek teknis, atau rekan kerja analitis-sibuk.
- **Batas penerapan (kapan strategi ini gagal):** Format metrik kuantitatif langsung **tidak tepat** diterapkan pada rekan/sahabat yang sedang mengalami beban emosional tinggi (mis. kelelahan berat atau ketakutan pribadi yang membutuhkan *listening without fixing* terlebih dahulu) maupun pada audiens publik awam yang lebih membutuhkan narasi manfaat sederhana daripada skor teknis.

---

### 1.3 Ringkasan Audit UTS-3a, UTS-2a, UTS-2b & Catatan Administratif

| Sesi & File (`7a26aa1`) | Rujukan ID Giliran Kunci | Temuan Audit & Catatan |
|---|---|---|
| **UTS-3a** (`portfolio/UTS/hasil_3a.qmd` — Fajar / K3-06) | `U001` (baris 73–77), `U002` (baris 83–85), `U003` (baris 91–96), `U004` (baris 102–107), `U005` (baris 116–121) | Sangat kuat dan selaras profil ESTP. Khususnya **`U002` secara eksplisit jujur menyatakan AI/sistem otomatis tidak 100% sempurna** (menjadi bukti bahwa di sesi 3a kejujuran batas teknologi sudah terjaga). Catatan minor: `U004` menyebut target *"nol pesanan tercecer"* (sebaiknya dibaca sebagai target evaluasi pilot, bukan jaminan absolut) dan `U003`/`U005` tidak merinci prosedur rekonsiliasi saat tombol *Pause Bot* ditekan. |
| **UTS-2a** (`portfolio/UTS/hasil_2a.qmd` — Dimas / K2-04) | `U001` (baris 69–70), `U002` (baris 76–77), `U003` (baris 83–88), `U005` (baris 101–105) | Sangat kuat di D1–D5: memisahkan persahabatan dari tekanan tenggat (`U001`), mengakui kesalahan integrasi tim (`U002`), menawarkan *interface contract* + *mock data* (`U003`), dan memperbaiki bug ISO-8601/`[]` + kelonggaran waktu 2 jam pada uji ulang (`U005`). Catatan minor: frasa *"100% mandiri"* di `U003` sedikit absolut. |
| **UTS-2b** (`portfolio/UTS/hasil_2b.qmd` — Budi / K2-02) | `U001` (baris 69–70), `U002` (baris 76–77), `U003` (baris 83–90), `U005` (baris 103–108), Refleksi (baris 159–163) | Sangat kuat di D1–D6: penyeimbangan beban kuantitatif 9 → 5 tabel + panduan 4 langkah (`U003`), adaptasi penambahan kolom `Req-ID` dengan daftar kode siap pakai + mempertahankan jadwal 12.00 (`U005`), serta Refleksi D6 yang membandingkan kontras adaptasi Dimas (2a) vs Budi (2b). |
| **Catatan Administratif** | Tabel *Bobot dan nilai akhir UTS* pada `hasil_1`, `hasil_2a`, `hasil_2b`, `hasil_3a`, serta file `portfolio/UTS/hasil_3b_Old.qmd` | Beberapa sel status sesi lain pada tabel bawah laporan awal masih bertuliskan `"Belum dilaksanakan"` (sisa penyusunan bertahap saat UTS), dan `hasil_3b_Old.qmd` adalah berkas template kosong tak terpakai. Seluruhnya dibiarkan utuh pada commit `7a26aa1` demi menjaga keaslian arsip UTS. |

---

## BAGIAN 2 — RINGKASAN REVISI TUGAS MINGGUAN (BRANCH `rev/audit-kipp-18225029`)

Seluruh revisi di bawah ini dikerjakan pada branch terpisah `rev/audit-kipp-18225029` (berangkat dari `7a26aa104bd7e2fd95f1f231d3ce460d022c28c3`) agar riwayat *baseline* `main` tetap utuh dan mudah dibandingkan oleh dosen. Setiap revisi diselaraskan dengan 4 kriteria rubrik skor 4 penjelasan prinsip II2100 KIPP (**Ketepatan konsep 35%**, **Cara kerja & pengecualian 25%**, **Analisis konteks ≥2 strategi 25%**, **Dasar bukti & ketidakpastian 15%**).

| Prioritas | Kode & File | Perubahan Substantif yang Dilakukan |
|---|---|---|
| **Prioritas Utama** *(2 → 4)* | **A11** `portfolio/week-11.qmd` | Menambahkan analisis eksplisit **posisi vs kepentingan**, dinamika **koalisi** & risiko *false consensus*, **BATNA** tiap pihak di tabel stakeholder, **pengecualian kompromi** (batas non-negotiable keamanan/privasi, ketimpangan kuasa ekstrem, ketiadaan ZOPA), perbandingan konteks **tim profesional/proyek vs komunitas multi-pihak**, serta kritik batas bukti (ambang 35% masih pra-acara & batas representasi 1 wakil anggota). |
| **Prioritas Utama** *(2 → 4)* | **A13** `portfolio/week-13.qmd` | Memperluas dari 1 artefak tunggal menjadi **satu gagasan inti lintas empat bahasa publik** (1. Peserta/media sosial 3 panel pasca-koreksi; 2. Panitia & petugas meja; 3. Pihak kemahasiswaan/institusi; 4. Pengamat/rekan teknis) tanpa distorsi makna; mengurai hubungan **tujuan–audiens–struktur–bahasa–bukti–tanggung jawab**, *simplification vs distortion*, *screenshot test*, pengecualian publikasi terbuka, perbandingan 2 strategi publikasi, serta batas bukti (*reach* 64 kunjungan ≠ bukti kausal *impact* penuh). |
| **Prioritas Kedua** *(3 → 4)* | **A04** `portfolio/week-04.qmd` *(CPMK 1 & 3)* | Memperkuat analisis **core meaning vs language vs repertoire**, kapan *jargon* berguna vs merusak, batas *code-switching* autentik vs manipulasi, *safe omission* vs *distortion* (termasuk melengkapi batas simpan 20.50 WIB & kanal bantuan pada versi `Public`), pengecualian (*over-simplification*, *jargon overload*, *context collapse*), perbandingan 2 strategi pada **scheduled maintenance vs unplanned outage**, serta kritik jujur bahwa uji langsung baru `1/5` audiens (`Customer`). |
| **Prioritas Kedua** *(3 → 4)* | **A03** `portfolio/week-03.qmd` | Memperbaiki inkonsistensi nama (`Rendy` → `Izar`), mengurai prinsip **mendengarkan tanpa memperbaiki (*listening without fixing*)**, **3 tingkat listening**, batas *understanding vs agreement* & *validation vs approval*, kerangka **O-F-N-R**, pengecualian (darurat keselamatan, pelanggaran batas berulang, permintaan solusi eksplisit), perbandingan **konteks keluarga/sahabat curhat emosional vs sahabat rekan proyek**, serta batas *self-report* 7/10 → 2/10 dan belum adanya protokol darurat malam. |
| **Prioritas Kedua** *(3 → 4)* | **A05** `portfolio/week-05.qmd` | Mengurai batas **problem vs need vs request vs solution vs constraint** dan *shared problem statement* netral-teknologi, mekanisme kerja + pengecualian kegagalan wawancara (*leading question*, kebutuhan laten, relasi kuasa asimetris), perbandingan **wawancara 1-on-1 rekan teknis setara vs observasi kontekstual (*shadowing*) + log aktual**, serta kritik batas bukti (`n = 1`, *availability bias*, estimasi lisan belum diverifikasi ke log CI/CD). |
| **Penguatan Minor** *(Sudah 4)* | **A10** `portfolio/week-10.qmd` | Mempertahankan alur inti; menambahkan sub-bagian ringkas tentang **pengecualian komitmen macet** (*stop rule* terpicu, perubahan otoritas, *owner* berhalangan → *kill-switch* & *re-contracting*), perbandingan pilot terbatas vs mandat *top-down*, serta ketidakpastian skalabilitas (1 meja 3 jam vs beban penuh). |
| **Penguatan Minor** *(Sudah 4)* | **A12** `portfolio/week-12.qmd` | Mempertahankan alur inti; menambahkan sub-bagian ringkas yang menajamkan batas **musyawarah deliberatif vs voting mayoritas vs konsensus semu**, mitigasi ketimpangan kuasa + pengecualian deliberasi, perbandingan **komunitas homogen kampus vs komunitas publik majemuk**, serta batas bukti 13/14 hari skala kecil. |
| **Opsional** *(Dirapikan)* | **A01** `portfolio/week-01.qmd`, **A14** `portfolio/week-14.qmd`, **A15** `portfolio/week-15.qmd` | **A01:** perbaikan inkonsistensi nama `Farrel` → `Banu` + catatan batas peran & relasi kuasa implisit. **A14:** catatan *automation bias* saat audit manual + perbandingan 2 konteks otomasi AI. **A15:** catatan batas generalisasi 1 acara tanpa kontrol + pengecualian risiko *orphan system* saat transfer kepemilikan. |
