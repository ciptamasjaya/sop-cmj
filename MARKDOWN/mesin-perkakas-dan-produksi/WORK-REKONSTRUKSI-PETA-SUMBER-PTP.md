# Dokumen Kerja — Peta Rekonstruksi Sumber PTP (139 Halaman)

> **Dokumen kerja audit, bukan SOP.** Dokumen ini berisi pemetaan, keputusan editorial, dan tugas verifikasi untuk rekonstruksi materi sumber. Jangan memasukkan catatan audit, status proyek, atau peta kerja ini ke dalam naskah SOP operasional.

## 1. Sasaran dan prinsip

Sumber: `MARKDOWN/mesin-perkakas-dan-produksi/SOP-BIDANG-PTP.md` (transkripsi PDF `SOP/SOP BIDANG PTP.pdf`, 139 penanda halaman).

Rekonstruksi dilakukan berdasarkan sumber; tidak menganggap transkripsi sebagai satu SOP tunggal. Materi teknis dan form tidak dihapus sebelum identitas serta batasnya diverifikasi. Kesalahan OCR/typo boleh diperbaiki pada hasil rekonstruksi, tetapi angka, kriteria, frekuensi, dan acceptance criteria tidak boleh ditafsirkan atau diubah tanpa dasar.

## 2. Peta segmentasi sumber (desk review)

| Halaman | Kelompok dokumen/materi terindikasi | Identitas / isi | Status dan keputusan |
|---|---|---|---|
| 1–2 | ITP / rencana pemeriksaan mesin perkakas dan produksi | ITP pemeriksaan pertama; review dokumen, visual, fungsi, pengukuran, NDT, load test; referensi dan peran H/W/I/RE/P/A/V | Artefak perencanaan inspeksi. Jangan digabung ke narasi SOP; verifikasi matriks dan applicability terhadap jenis mesin. |
| 3 | Sampul dan pengesahan prosedur mesin perkakas dan produksi | Tertera 009.8-SOP-CMJ-002, revision 005, efektif 12 Desember 2024 | Verifikasi ID dan cakupan dokumen dari PDF. |
| 4–15 | Prosedur riksa uji umum (konten ber-header Penggerak Mula) | Maksud, scope, referensi, K3, personil, alat, pra-inspeksi, klasifikasi primer/sekunder, alur kerja, langkah inspeksi, PT/MT, running/function test, reporting | Kandidat SOP induk atau prosedur yang tertanam. Header yang salah/berulang harus dikonfirmasi. Rekonstruksi sebagai SOP bidang hanya setelah batas dan ID diklarifikasi. |
| 16–46 | Checklist/form mesin perkakas dan produksi | Formulir/checklist inspeksi dan pengujian serta bagian JSA terindikasi | Artefak form tersendiri; pemetaan per form dan halaman perlu verifikasi. |
| 47–48 | ITP kelompok transmisi tenaga mekanik | Visual, pelumasan, safety device, dimensi, kebersihan, grounding, getaran, kebisingan, fungsi, pencahayaan, load test | Matriks inspeksi spesifik; frekuensi dan uji beban perlu review. |
| 49 | Sampul/identitas transmisi | Tertera 009.8-SOP-CMJ-003 | Identitas kandidat dokumen transmisi; konfirmasi PDF. |
| 50–61 | Prosedur/checklist transmisi | Prosedur umum ber-header Penggerak Mula, langkah dan checklist transmisi | Perlu identifikasi apakah prosedur tersalin atau salah header; jangan menganggap header valid. |
| 62–67 | Form/checklist transmisi dan JSA | Formulir pemeriksaan/pengujian; JSA terindikasi | Pisahkan dari SOP dan verifikasi batas form/JSA. |
| 68–69 | ITP kelompok tanur/furnace | Struktur, sistem pemanas, saluran gas/udara, refractory, pendingin, safety device, pengukuran dan load test | ITP spesifik tanur; kriteria test harus sesuai desain/OEM dan risiko. |
| 70 | Sampul/identitas tanur | Tertera 009.8-SOP-CMJ-004 | Konfirmasi ID dan cakupan pada PDF. |
| 71–82 | Prosedur/checklist tanur | Prosedur umum ber-header Penggerak Mula dan pemeriksaan tanur | Header/isi kemungkinan salinan lintas dokumen; verifikasi dan rekonstruksi. |
| 83–100 | Form/checklist tanur | Formulir/checklist pemeriksaan dan pengujian | Form tersendiri; identifikasi tiap form. |
| 101–102 | JSA / batas segmen | JSA dan pemisah segmen terindikasi | Verifikasi batas dan apakah JSA spesifik tanur. |
| 103–104 | ITP kelompok diesel | Struktur, pelumasan, bahan bakar, pendingin, safety device, putaran, grounding, listrik, pengukuran dan load test | ITP spesifik penggerak diesel; review test applicability. |
| 105 | Pemisah/identitas segmen | Tidak jelas dari transkripsi | Verifikasi PDF. |
| 106–116 | Prosedur/checklist penggerak mula | Prosedur ber-header Penggerak Mula; persiapan, review, visual, pengukuran, NDT, test | Kandidat prosedur khusus penggerak mula; validasi ID, scope, batas dan metode. |
| 117–136 | Form/checklist penggerak mula dan JSA | Formulir pemeriksaan/pengujian; JSA terindikasi | Artefak form/JSA; mapping form dan halaman. |
| 137–139 | JSA penggerak mula (indikasi) | JSA review dokumen, visual, function/load test, NDT, safety device dan penutupan | Konfirmasi overlap/duplikasi dengan JSA halaman sebelumnya. |

## 3. Pemisahan artefak target

Pemisahan berikut adalah arsitektur hasil, bukan penetapan bahwa semua dokumen sudah tersedia/tervalidasi.

- **SOP operasional bidang:** workflow, tanggung jawab, prasyarat, pengendalian K3, pemilihan metode, penanganan hasil, laporan, dan document control. Tidak berisi catatan audit atau progres penataan.
- **Instruksi/metode teknis:** prosedur khusus mesin/metode yang membutuhkan rincian teknis mandiri dan dapat ditelusuri.
- **ITP:** rencana titik pemeriksaan, referensi, kriteria, frekuensi/coverage, hold/witness/review dan tanggung jawab.
- **Checklist/form:** lembar rekaman identifikasi unit, pemeriksaan, pengukuran, test, hasil, temuan, rekomendasi, disposition dan tanda tangan.
- **JSA:** analisis bahaya dan pengendalian untuk aktivitas yang ditentukan, bukan lampiran generik yang otomatis berlaku untuk semua mesin.
- **Dokumen kerja audit:** peta halaman, discrepancy log, catatan verifikasi, keputusan editorial dan status batch (disimpan terpisah dari dokumen SOP).

## 4. Isu prioritas verifikasi

1. Header prosedur pada halaman 4–15, 50–61, 71–82, 106–116 tampak memakai identitas 009.8-SOP-CMJ-001 Penggerak Mula meskipun materi membahas mesin perkakas, transmisi, dan tanur. Verifikasi terhadap PDF dan tetapkan identitas yang benar.
2. Sampul yang terindikasi: 002 mesin perkakas, 003 transmisi, 004 tanur. Konfirmasi nomor, judul, revisi, dan halaman masing-masing.
3. ITP generik dengan uji beban 25–100% tidak otomatis berlaku pada semua mesin. Applicability, load, metode, batas, acceptance dan sumbernya harus ditentukan khusus.
4. Pengukuran, NDT, running test, dan safety-device test membutuhkan metode, kondisi, kompetensi, alat terkalibrasi/terverifikasi, acceptance basis, serta abort/stop criteria.
5. Jangan mengubah istilah primer/sekunder menjadi keputusan kelayakan universal tanpa dasar regulasi, engineering dan risk assessment.
6. JSA tampak berulang/bercampur di beberapa segmen; verifikasi identitas, scope dan batas.
7. OCR/transkripsi belum cukup untuk mengesahkan tabel, diagram, angka, tulisan tangan, atau konten visual. Perlu pemeriksaan PDF sumber.

## 5. Rencana kerja rekonstruksi

- [ ] Verifikasi segmentasi dan identitas dokumen terhadap PDF sumber (termasuk tabel/diagram).
- [ ] Buat discrepancy register terpisah: page, teks/visual sumber, masalah OCR/struktur, usulan, status verifikasi.
- [ ] Rekonstruksi SOP bidang sebagai naskah operasional yang bersih; hindari catatan audit dan metadata proyek.
- [ ] Identifikasi dan pisahkan ITP, form/checklist, dan JSA per jenis mesin/dokumen.
- [ ] Review teknis metode dan kriteria yang berisiko tinggi; pertahankan nilai sumber sampai keputusan tervalidasi.
- [ ] Review oleh SME, validasi lapangan, approval, revision control.

## 6. Batas pekerjaan tahap ini

Peta ini hanya berdasarkan desk review transkripsi Markdown. Belum merupakan verifikasi terhadap PDF asli, approval teknis, atau penetapan kelaikan. Peta halaman bersifat sementara sampai diperiksa terhadap sumber visual.


## 7. Acuan regulasi eksternal dan koreksi cakupan bidang

### 7.1 Cakupan resmi PTP

Permenaker Nomor 38 Tahun 2016 tentang K3 Pesawat Tenaga dan Produksi (tercatat **berlaku** pada JDIH Kemnaker saat ditelusuri 28 November 2026) menetapkan cakupan PTP pada Pasal 4 ayat (2), yaitu empat kelompok:

1. **Penggerak mula** — BAB IV, Pasal 29–37.
2. **Mesin perkakas dan produksi** — BAB V, Pasal 38–83.
3. **Transmisi tenaga mekanik** — BAB VI, Pasal 84–92.
4. **Tanur (furnace)** — BAB VII, Pasal 93–109.

Klasifikasi ini dipakai sebagai kerangka audit sumber 139 halaman. Nama folder saat ini `mesin-perkakas-dan-produksi` tidak boleh dipahami sebagai batas keseluruhan bidang PTP; folder tersebut menampung dokumen sumber bidang yang mencakup keempat kelompok di atas.

### 7.2 Pemeriksaan dan pengujian

Regulasi mencakup siklus perencanaan, pembuatan, pemasangan/perakitan, pemakaian/pengoperasian, pemeliharaan, perbaikan, perubahan/modifikasi, pemeriksaan dan pengujian. Karena itu rekonstruksi SOP riksa uji tidak boleh menyamakan seluruh mesin dengan satu metode uji universal. Applicability pemeriksaan, NDT, fungsi, pengukuran, load test, kriteria dan interval harus ditentukan per kelompok, jenis, konstruksi, risiko dan basis teknis.

### 7.3 Lampiran regulasi

Lampiran Permenaker 38/2016 mencantumkan tabel parameter roda gerinda (termasuk diameter poros/tebal, kecepatan operasi dan kecepatan tes), tabel jumlah/kualifikasi operator, formulir pemeriksaan dan pengujian, serta contoh surat/sticker. Materi lampiran tersebut perlu diperiksa relevansinya dan dipetakan ke artefak yang tepat; jangan disalin secara generik ke checklist seluruh jenis PTP.

### 7.4 Sumber referensi

- [JDIH Kemnaker — Permenaker Nomor 38 Tahun 2016](https://jdih.kemnaker.go.id/peraturan/detail/1430/peraturan-menteri-ketenagakerjaan-nomor-38-tahun-2016) (metadata/status dan informasi peraturan).
- [PDF Permenaker 38/2016 — JDIH Kemnaker](https://jdih.kemnaker.go.id/asset/data_puu/permen_38_2016.pdf) (naskah regulasi; perlu ditelaah langsung saat validasi pasal dan lampiran).
- [PDF Permenaker 38/2016 — Database Peraturan BPK](https://peraturan.bpk.go.id/Download/138027/Kemnaker%20No.%2038%20Tahun%202016.pdf) (lampiran: formulir riksa uji, tabel, dan contoh dokumen).

### 7.5 Batas verifikasi eksternal

Penelusuran regulasi dan referensi web memperjelas cakupan dan struktur regulasi, tetapi belum memverifikasi setiap penanda halaman PDF sumber CMJ. PDF sumber asli 139 halaman masih harus dibandingkan secara visual untuk memastikan nomor dokumen, sampul, header/footer, batas checklist/JSA, tabel, gambar, angka dan OCR. Status peta tetap desk review hingga langkah tersebut selesai.
