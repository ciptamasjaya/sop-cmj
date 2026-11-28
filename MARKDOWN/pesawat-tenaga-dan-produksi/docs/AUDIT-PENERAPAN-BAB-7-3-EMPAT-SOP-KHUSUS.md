# Audit Penerapan Bab 7.3 SOP Payung PTP pada Empat SOP Khusus

> **Status: DOKUMEN KERJA AUDIT — bukan SOP, bukan formulir operasional, dan bukan persetujuan teknis.** Audit ini menilai keterhubungan isi empat SOP khusus dengan sembilan kelompok dokumen perencanaan pada Bab 7.3 SOP Payung PTP serta keberadaan artefak pendukung di repositori pada commit dasar yang diperiksa.

> **Pembaruan status (28 November 2026):** pada commit dasar `e846d53`, seluruh SOP dan template masih berlabel draft. Setelah peninjauan struktural, label terkini menjadi "TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU" untuk SOP dan "TEMPLATE TELAH DITINJAU — BELUM DISETUJUI" untuk form. Temuan audit ini tetap menggambarkan kondisi pada commit dasar tersebut.

## 1. Identitas dan batas audit

- Repositori: `ciptamasjaya/sop-cmj`
- Branch dasar yang diperiksa: `main`
- Commit dasar: `e846d53278c278f5f9849809d8b52d60a5dced10`
- Ruang lingkup:
  1. SOP Riksa Uji Mesin Perkakas dan Produksi;
  2. SOP Riksa Uji Transmisi Tenaga Mekanik;
  3. SOP Riksa Uji Tanur (Furnace);
  4. SOP Riksa Uji Penggerak Mula.
- Acuan utama: Bab 7.3 SOP Payung Riksa Uji PTP dan sembilan template FORM-PTP-01 sampai FORM-PTP-09 di folder `forms/`.

Audit ini merupakan pemeriksaan isi repositori/desk review. Audit tidak mencakup verifikasi visual PDF sumber, penilaian kesesuaian teknis oleh SME, legal opinion, uji lapangan, atau pengesahan dokumen.

## 2. Kriteria penilaian

Setiap kelompok dokumen dinilai dengan membedakan tiga hal:

1. **Disebut/diatur dalam SOP:** terdapat instruksi, kewajiban, atau daftar dokumen yang relevan di dalam naskah SOP khusus.
2. **Template induk tersedia:** terdapat template generik pada folder `forms/`, tetapi belum tentu telah diisi atau disesuaikan untuk kelompok/jenis peralatan.
3. **Artefak khusus tersedia:** terdapat formulir, ITP, checklist, prosedur, rencana, atau rekaman tersendiri yang isinya telah disesuaikan dengan kelompok/jenis peralatan.

Keberadaan referensi di `docs/`, daftar dokumen pada bagian “Dokumen terkait”, atau uraian langkah pemeriksaan di dalam SOP **tidak dihitung sebagai artefak operasional tersendiri**. Template induk generik juga tidak dihitung sebagai checklist, ITP, JSA, atau prosedur teknis khusus yang telah selesai.

Status:
- **Ada dalam SOP:** kewajiban/uraian telah disebut, tetapi artefak khusus belum terbukti tersedia.
- **Template generik:** template induk tersedia di `forms/`, belum khusus untuk objek terkait.
- **Belum tersedia:** artefak khusus belum ditemukan di folder `forms/` atau sebagai dokumen terkendali terpisah.
- **Bersyarat:** dibuat hanya jika relevan dengan objek, metode, risiko, regulasi, kontrak, atau persyaratan pemilik/pengelola.

## 3. Hasil ringkas per SOP

### 3.1 Mesin Perkakas dan Produksi

**Bagian yang diperiksa:** §7.3 “Penetapan scope, metode dan kriteria”, §7.4 “Penyusunan ITP dan checklist”, §7.5 “Persiapan keselamatan dan pelaksanaan”, §11.3, serta §12.1–§12.3.

Temuan:
- SOP telah mengatur penetapan scope, metode, kriteria, ITP, checklist, JSA, kesiapan alat, izin, isolasi energi, dan pengujian khusus.
- §12 menyebut checklist pemeriksaan visual, kondisi shutdown, pengukuran/dimensi, pengujian fungsi/perangkat keselamatan, pengujian khusus/NDT/performance/load test, dan lembar temuan.
- Daftar tersebut masih berupa daftar dokumen yang dapat diperlukan. Naskah secara eksplisit menyatakan lampiran yang belum disusun/disahkan tidak boleh dianggap sebagai formulir resmi.
- Tidak ditemukan ITP khusus maupun checklist terpisah yang siap digunakan untuk tipe mesin perkakas/produksi. FORM-PTP-02 dan FORM-PTP-04 hanya template induk generik.
- Tidak ditemukan JSA khusus mesin perkakas/produksi, prosedur teknis khusus per metode/mesin, rencana NDT khusus, atau rencana kerja/personel per pekerjaan sebagai artefak khusus.

**Penilaian:** tata cara perencanaan telah dibahas dalam SOP, tetapi implementasi dokumen pendukung khusus belum lengkap.

### 3.2 Transmisi Tenaga Mekanik

**Bagian yang diperiksa:** §7.3 “Review dokumen”, §7.4 “Penetapan scope, ITP, dan checklist”, §12 “Dokumen terkait”, serta ketentuan persiapan dan rekaman pekerjaan.

Temuan:
- SOP mensyaratkan ITP dan checklist berdasarkan identifikasi aktual unit serta menyebut komponen/titik, metode, referensi, kriteria, alat, kondisi pemeriksaan, pihak terkait, rekaman, dan hold/witness/review point.
- §12 menyebut ITP transmisi, checklist transmisi sabuk, rantai, dan roda gigi/gearbox; lembar pengukuran alignment, tension/slack, elongasi, backlash, run-out, getaran, dan temperatur; JSA; instruksi NDT/pengujian khusus; serta formulir temuan.
- Dokumen-dokumen pada daftar §12 belum ditemukan sebagai artefak khusus di folder `forms/`. Penyebutan di daftar dokumen terkait tidak membuktikan bahwa dokumen tersebut telah dibuat.
- FORM-PTP-02, FORM-PTP-03, FORM-PTP-04, FORM-PTP-05, FORM-PTP-06, FORM-PTP-07, FORM-PTP-08, dan FORM-PTP-09 tersedia sebagai template induk, tetapi belum disesuaikan untuk sabuk, rantai, gearbox, atau konfigurasi transmisi tertentu.
- Tidak ditemukan ITP, checklist, JSA, lembar pengukuran, atau prosedur teknis transmisi yang berdiri sendiri dan siap digunakan.

**Penilaian:** kebutuhan dokumen telah diidentifikasi dengan cukup spesifik, tetapi sebagian besar masih berupa daftar kebutuhan; artefak khusus belum tersedia.

### 3.3 Tanur (Furnace)

**Bagian yang diperiksa:** §7.3 “Penetapan ITP dan checklist”, §7.4 “Peralatan”, §11, dan §12 “Dokumen terkait”.

Temuan:
- SOP menetapkan ITP dan checklist harus spesifik menurut jenis, desain, proses, dan kondisi unit. Elemen minimum item pemeriksaan juga sudah disebut.
- §12 menyebut ITP sesuai jenis/configuration; checklist blast furnace, basic oxygen furnace, electric arc furnace, reheating furnace, kiln/oven; JSA tanur; prosedur NDT; prosedur pengujian burner/BMS, interlock, cooling system, safety device dan emergency stop; serta lembar pengukuran.
- Tidak ditemukan ITP atau checklist terpisah untuk jenis tanur tersebut. FORM-PTP-02 dan FORM-PTP-04 hanya template induk generik.
- Tidak ditemukan JSA khusus tanur, prosedur uji burner/BMS atau interlock, prosedur NDT khusus, maupun lembar pengukuran khusus sebagai artefak terpisah.
- FORM-PTP-03, FORM-PTP-05, FORM-PTP-06, FORM-PTP-07, FORM-PTP-08, dan FORM-PTP-09 dapat menjadi kerangka awal, tetapi belum merupakan dokumen khusus tanur yang sudah direview dan disetujui.

**Penilaian:** persyaratan perencanaan telah diuraikan, namun dokumen khusus tanur yang disebut sebagai dokumen terkait belum tersedia sebagai artefak terpisah.

### 3.4 Penggerak Mula

**Bagian yang diperiksa:** §7.3 “Penetapan ITP dan checklist”, §7.4 “Peralatan”, §11, dan §12 “Dokumen terkait”.

Temuan:
- SOP mensyaratkan ITP/checklist sesuai tipe dan konfigurasi unit, serta menyebut lima kelompok sumber checklist: motor diesel, turbin uap, turbin gas, turbin air, dan turbin angin.
- §12 menyebut ITP penggerak mula; checklist motor diesel/motor bakar, turbin uap, turbin gas, turbin air, dan turbin/kincir angin; JSA; prosedur NDT; prosedur pengujian governor, overspeed trip, emergency stop, generator, sistem pembakaran dan sistem bantu; serta lembar pengukuran.
- Tidak ditemukan lima checklist khusus tersebut sebagai file formulir terpisah. Uraian pemeriksaan peralatan di dalam SOP bukan pengganti checklist yang memiliki kolom hasil, kriteria, bukti, dan pengesahan.
- Tidak ditemukan ITP khusus, JSA khusus, prosedur uji proteksi/pengujian fungsi, atau lembar pengukuran spesifik sebagai artefak terpisah.
- FORM-PTP-02 sampai FORM-PTP-09 tersedia sebagai template induk generik, bukan dokumen yang sudah diisi/disesuaikan untuk setiap tipe penggerak mula.

**Penilaian:** pemetaan jenis peralatan dan kebutuhan dokumen relatif jelas, tetapi artefak khusus belum tersedia.

## 4. Matriks penerapan sembilan kelompok dokumen Bab 7.3

| Kelompok dokumen Bab 7.3 | Mesin Perkakas & Produksi | Transmisi Tenaga Mekanik | Tanur | Penggerak Mula |
|---|---|---|---|---|
| 1. Rencana kerja dan personel (FORM-01) | Peran/persiapan dijelaskan; rencana khusus belum ditemukan | Persiapan dan koordinasi dijelaskan; rencana khusus belum ditemukan | Persiapan disebut; rencana khusus belum ditemukan | Persiapan disebut; rencana khusus belum ditemukan |
| 2. ITP (FORM-02) | ITP diwajibkan; ITP khusus belum ditemukan | ITP diwajibkan; ITP khusus belum ditemukan | ITP spesifik jenis diwajibkan; ITP khusus belum ditemukan | ITP spesifik tipe diwajibkan; ITP khusus belum ditemukan |
| 3. JSA/risk assessment (FORM-03) | JSA disebut; JSA khusus belum ditemukan | JSA disebut; JSA khusus belum ditemukan | JSA disebut; JSA khusus belum ditemukan | JSA disebut; JSA khusus belum ditemukan |
| 4. Checklist/form pemeriksaan (FORM-04) | Jenis checklist disebut; file checklist khusus belum ditemukan | Checklist sabuk/rantai/gearbox disebut; file belum ditemukan | Checklist beberapa jenis tanur disebut; file belum ditemukan | Checklist lima tipe penggerak mula disebut; file belum ditemukan |
| 5. Prosedur/instruksi teknis (FORM-05) | Metode dan langkah ada di SOP; prosedur khusus terpisah belum ditemukan | Instruksi NDT/pengujian khusus disebut; file belum ditemukan | Prosedur burner/BMS, interlock, NDT disebut; file belum ditemukan | Prosedur uji governor/proteksi/NDT disebut; file belum ditemukan |
| 6. Register alat ukur/peralatan uji (FORM-06) | Kebutuhan dan status alat disebut; register khusus belum ditemukan | Alat ukur disebut menurut parameter; register khusus belum ditemukan | Alat ukur disebut menurut metode; register khusus belum ditemukan | Daftar alat disebut menurut tipe/parameter; register khusus belum ditemukan |
| 7. Rencana NDT/pengujian khusus (FORM-07) | Bersyarat menurut scope; rencana khusus belum ditemukan | Bersyarat; instruksi NDT/pengujian disebut tetapi belum ditemukan | Bersyarat; prosedur NDT/pengujian disebut tetapi belum ditemukan | Bersyarat; prosedur NDT/pengujian disebut tetapi belum ditemukan |
| 8. Isolasi energi/LOTO dan izin kerja (FORM-08) | Pengendalian dan prosedur lokasi disebut; rencana pekerjaan khusus belum ditemukan | Isolasi energi dan izin lokasi disebut; rencana khusus belum ditemukan | Isolasi/izin disebut; rencana khusus belum ditemukan | Isolasi/izin disebut; rencana khusus belum ditemukan |
| 9. Pengamanan area, komunikasi, tanggap darurat (FORM-09) | Koordinasi/pengamanan disebut; rencana khusus belum ditemukan | Koordinasi/pengamanan disebut; rencana khusus belum ditemukan | Pengendalian bahaya dan darurat disebut; rencana khusus belum ditemukan | Pengendalian bahaya dan darurat disebut; rencana khusus belum ditemukan |

**Makna matriks:** semua empat SOP telah memuat sebagian tata cara atau kebutuhan dokumen. Namun, untuk sembilan kelompok Bab 7.3, keberadaan template generik di folder `forms/` tidak membuktikan bahwa dokumen khusus per kelompok PTP telah dibuat. Pada saat audit, tidak ditemukan artefak khusus peralatan yang cukup untuk menyatakan Bab 7.3 telah terimplementasi penuh pada empat SOP khusus.

## 5. Status sembilan template induk di folder forms

Pada commit dasar audit, folder `MARKDOWN/pesawat-tenaga-dan-produksi/forms/` berisi sembilan template berikut:

1. FORM-PTP-01 — Rencana kerja dan personel.
2. FORM-PTP-02 — ITP.
3. FORM-PTP-03 — JSA/risk assessment.
4. FORM-PTP-04 — Checklist/form pemeriksaan.
5. FORM-PTP-05 — Register prosedur/instruksi teknis.
6. FORM-PTP-06 — Register alat ukur/peralatan uji.
7. FORM-PTP-07 — Rencana NDT/pengujian khusus.
8. FORM-PTP-08 — Rencana isolasi energi/LOTO dan izin kerja.
9. FORM-PTP-09 — Pengamanan area, komunikasi, dan tanggap darurat.

Kesembilan file tersebut merupakan template induk draft pada commit dasar audit; label terkininya adalah template hasil peninjauan, bukan dokumen disetujui. Template tidak otomatis menjadi dokumen khusus mesin perkakas, transmisi, tanur, atau penggerak mula. Formulir harus diturunkan/dilengkapi sesuai objek dan metode, direview personel kompeten, serta disetujui sesuai kewenangan sebelum dipakai.

## 6. Gap utama dan tindak lanjut yang diperlukan

### 6.1 Gap lintas kelompok

1. Belum ada paket ITP khusus untuk masing-masing dari empat kelompok PTP.
2. Belum ada checklist teknis terpisah per jenis/konfigurasi peralatan yang disebut dalam SOP.
3. Belum ada JSA yang diturunkan untuk bahaya khas masing-masing kelompok dan aktivitas.
4. Belum ada prosedur/instruksi teknis terpisah untuk metode atau pengujian khusus yang dirujuk SOP.
5. Belum ada register alat ukur/peralatan uji yang diisi dan dipetakan ke metode/parameter tiap kelompok.
6. Belum ada rencana NDT/pengujian khusus yang diturunkan ke objek dan metode tertentu.
7. Belum ada rencana koordinasi LOTO/izin kerja per pekerjaan; pelaksanaan tetap mengikuti sistem resmi pemilik/pengelola.
8. Belum ada rencana pengamanan area, komunikasi, dan tanggap darurat yang diisi untuk pekerjaan tertentu.

### 6.2 Gap spesifik kelompok

- **Mesin Perkakas dan Produksi:** perlu pemetaan tipe mesin dan sistem/komponen yang diperiksa; checklist visual, shutdown, dimensi, fungsi/perangkat keselamatan; ITP dan JSA menurut tipe serta aktivitas. Jangan menganggap satu checklist generik cocok untuk semua mesin.
- **Transmisi Tenaga Mekanik:** perlu checklist terpisah untuk transmisi sabuk, rantai, dan roda gigi/gearbox; lembar ukur alignment, tension/slack, elongasi, backlash, run-out, getaran dan temperatur; ITP/JSA sesuai konfigurasi dan kondisi operasi.
- **Tanur:** perlu checklist/ITP menurut jenis dan proses (blast furnace, BOF, EAF, reheating furnace, kiln/oven bila masuk lingkup); prosedur pengujian burner/BMS, interlock, cooling system dan emergency stop; JSA berdasarkan energi panas, gas/proses, refractory, atmosfer, dan akses aktual.
- **Penggerak Mula:** perlu checklist/ITP terpisah untuk motor bakar/diesel, turbin uap, turbin gas, turbin air, dan turbin angin; prosedur pengujian governor, overspeed trip, emergency stop, generator dan sistem bantu; JSA sesuai sumber energi, fluida, rotating equipment, pembakaran, serta akses/ketinggian.

Rincian parameter, frekuensi, metode, batas ukur dan acceptance criteria tidak ditetapkan oleh audit ini. Semua harus ditelusuri ke regulasi yang berlaku, desain, OEM, standar/kode yang relevan, serta review personel kompeten.

## 7. Urutan prioritas penyelesaian

Urutan kerja yang direkomendasikan setelah audit:

1. **Checklist khusus** per jenis/konfigurasi peralatan, karena menjadi dasar identifikasi item, hasil, bukti, dan keterbatasan pemeriksaan.
2. **ITP khusus** yang memetakan urutan kerja, metode, kriteria, rekaman, personel, dan witness/hold/review point.
3. **JSA/risk assessment khusus** yang menghubungkan tahapan kerja dengan bahaya dan pengendalian aktual.
4. **Prosedur/instruksi teknis dan rencana pengujian/NDT** sesuai metode yang benar-benar akan dilaksanakan.
5. **Register alat ukur/peralatan uji**, serta rencana kerja/personel, LOTO/izin, pengamanan area, komunikasi dan tanggap darurat untuk digunakan per pekerjaan.

Penyelesaian dapat dikelompokkan per jenis peralatan dan diajukan melalui PR terpisah. Dokumen yang belum divalidasi harus tetap berstatus draft/belum disetujui.

## 8. Kesimpulan audit

**Kesimpulan: penerapan Bab 7.3 pada empat SOP khusus belum lengkap pada tingkat artefak dokumen pendukung.**

Keempat SOP telah mengatur sebagian kewajiban perencanaan dan menyebut dokumen yang dibutuhkan. Sembilan template induk juga telah tersedia di folder `forms/`. Namun, ITP, checklist, JSA, prosedur teknis, lembar pengukuran, rencana pengujian, serta dokumen perencanaan yang spesifik untuk tipe/konfigurasi peralatan belum terbukti tersedia sebagai artefak terpisah yang siap direview dan disahkan.

Dengan demikian:
- audit ini tidak menyatakan empat SOP telah memenuhi implementasi Bab 7.3;
- daftar dokumen di bagian “Dokumen terkait” tidak dihitung sebagai dokumen yang telah dibuat;
- template induk generik tidak dihitung sebagai dokumen khusus peralatan;
- dokumen di `docs/` hanya menjadi bukti analisis/rekonstruksi, bukan implementasi;
- pada commit dasar audit, seluruh SOP dan template berstatus draft; label terkini menunjukkan hasil peninjauan, bukan pengesahan, sampai validasi teknis/legal, review pihak kompeten, dan persetujuan formal diselesaikan.

## 9. Referensi repositori yang diperiksa

- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`, khususnya §7.3.
- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`, khususnya §7.3–§7.5, §11.3, dan §12.
- `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`, khususnya §7.3–§7.4 dan §12.
- `../sop/SOP-RIKSA-UJI-TANUR-FURNACE.md`, khususnya §7.3–§7.4 dan §12.
- `../sop/SOP-RIKSA-UJI-PENGGERAK-MULA.md`, khususnya §7.3–§7.4 dan §12.
- `../forms/FORM-PTP-01-RENCANA-KERJA-DAN-PERSONEL.md` sampai `../forms/FORM-PTP-09-RENCANA-PENGAMANAN-KOMUNIKASI-TANGGAP-DARURAT.md`.
