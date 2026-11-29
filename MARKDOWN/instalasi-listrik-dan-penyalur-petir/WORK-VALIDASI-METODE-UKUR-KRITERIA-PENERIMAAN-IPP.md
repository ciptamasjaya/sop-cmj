# WORK — Validasi Metode Ukur dan Kriteria Penerimaan IPP (Paket B)

> Tahap 11/13. Dokumen validasi teknis kerja. Belum menjadi prosedur ukur lapangan atau penetapan nilai lulus/gagal. Metode dan kriteria harus dikunci dari regulasi konsolidasi, standar edisi yang berlaku/diadopsi, desain/as-built, serta instruksi alat dan prosedur keselamatan.

## 1. Tujuan dan batas

Menentukan metode yang layak untuk parameter checklist B9 dan item B6/B7/B8 yang memerlukan pengukuran, membedakan pengujian dari observasi, dan membuat daftar kriteria penerimaan yang wajib diverifikasi sebelum pemeriksaan lapangan.

**Tidak ada angka universal yang disahkan dalam dokumen ini.** Nilai 5 ohm dari naskah PER.02/MEN/1989, interval pemeriksaan, batas kontinuitas, tegangan uji, jarak, dan kriteria SPD tidak dipindahkan menjadi kriteria pass/fail tanpa review applicability, konsolidasi, standar, desain dan metode.

## 2. Gerbang validasi sebelum pengukuran

| Gerbang | Hal yang harus dipastikan | Bukti/rekaman |
|---|---|---|
| G1 — Ruang lingkup | Identitas sistem, konfigurasi, batas, objek dan titik uji; alasan item applicable | Gambar/as-built, daftar titik |
| G2 — Basis kriteria | Regulasi konsolidasi, standar (nomor/edisi/klausul), desain, pabrikan; prioritas dan konflik sumber | Register sumber, klausul dan keputusan reviewer |
| G3 — Metode | Metode sesuai parameter, konfigurasi sistem, tujuan, kondisi, keterbatasan dan pengaruh paralel path | Prosedur/lembar metode disetujui |
| G4 — Keselamatan | JSA, izin, isolasi/LOTO bila diperlukan, bahaya induksi/sambaran, akses, cuaca, kontrol energi dan personel | Permit, JSA, briefing |
| G5 — Instrumen | Jenis alat, identitas, rentang, resolusi, kondisi, status kalibrasi/verifikasi dan kesesuaian | Rekaman alat |
| G6 — Kondisi uji | Kondisi lingkungan/tanah, konfigurasi, objek terhubung/terisolasi, waktu dan kondisi yang memengaruhi hasil | Catatan kondisi |
| G7 — Pelaksanaan | Titik ukur, koneksi alat, prosedur, data mentah, pengulangan dan penyimpangan | Data ukur, foto/sketsa |
| G8 — Interpretasi | Hasil dibandingkan hanya terhadap kriteria yang ditetapkan sebelumnya; ketidakpastian/keterbatasan dicatat | Evaluasi dan keputusan |
| G9 — Tindak lanjut | Hasil abnormal, pengujian tidak dapat dilakukan, atau hasil tidak konklusif dikomunikasikan dan ditindaklanjuti | Temuan, rekomendasi, close-out |

Jika salah satu gerbang kritis belum terpenuhi, pengukuran tidak boleh menghasilkan keputusan penerimaan. Status dicatat sebagai **belum dapat dinilai / basis pending**.

## 3. Validasi parameter dan metode — B9

| ID | Parameter/objek | Metode kandidat (bukan instruksi final) | Kondisi/risiko metodologis yang harus dinilai | Basis kriteria penerimaan yang harus dikonfirmasi |
|---|---|---|---|---|
| B9-01 | Kontinuitas jalur penghantar, komponen dan sambungan yang relevan | Pengukuran resistansi/continuity dengan instrumen dan teknik yang sesuai; teknik low-resistance measurement dapat dipertimbangkan untuk sambungan bila diperlukan | Jalur paralel, kontak probe, panjang/rute, isolasi bagian uji, resolusi alat, nilai lead/contact resistance; continuity buzzer semata tidak selalu membuktikan kualitas sambungan | Klausul standar/desain untuk jalur yang diuji, batas yang relevan, teknik ukur, kondisi dan toleransi |
| B9-02 | Sistem/elektroda pembumian | Metode earth resistance yang sesuai konfigurasi; metode fall-of-potential dapat dipertimbangkan jika ruang, geometri dan kondisi memungkinkan; metode alternatif hanya jika valid applicability | Konfigurasi elektroda, sistem terhubung, jalur paralel, lokasi auxiliary electrodes, keterbatasan ruang, kondisi tanah, interferensi dan repeatability | Kriteria regulasi/standar/desain yang applicable; bukan otomatis angka tunggal; dokumentasikan metode dan konfigurasi |
| B9-03 | Bonding/equipotential connection | Uji kontinuitas atau resistansi sambungan menggunakan metode yang sesuai objek dan persyaratan | Jalur paralel dapat menutupi sambungan bermasalah; tentukan objek, titik, isolasi jika aman/diizinkan, dan teknik pengukuran | Persyaratan bonding dari desain/standar dan parameter yang dipilih; tidak menyamakan semua bonding dengan satu batas |
| B9-04 | SPD | Inspeksi status/indikator, identifikasi, koneksi, proteksi dan dokumentasi; uji listrik khusus hanya jika metode/pabrikan/standar mengizinkan dan alat/prosedur tersedia | SPD tidak dapat disimpulkan sehat hanya dari indikator; jangan melakukan megger/tes hipot pada SPD atau rangkaian tanpa memastikan metode, disconnect/protection dan izin pabrikan | Spesifikasi SPD, pabrikan, standar produk/instalasi dan koordinasi desain; kriteria visual/indikator dan uji harus dibedakan |
| B9-05 | Kondisi pasca-sambaran | Inspeksi visual dan dokumenter; pengukuran/uji tambahan berbasis dampak dan risiko | Kerusakan tersembunyi, sistem yang tidak terakses, indikasi panas, perubahan sambungan, dan kondisi instalasi lain yang terdampak | Kriteria komponen dan desain; trigger serta cakupan uji tambahan dicatat |
| B9-06 | Parameter lain | Tentukan kasus per kasus; jangan menambahkan parameter tanpa tujuan dan basis | Scope, risiko, alat, kompetensi, dampak dan metode | Sumber, klausul, parameter, batas, dan keputusan reviewer harus dicatat |

## 4. Peninjauan metode khusus

### 4.1 Kontinuitas
- Identifikasi segmen yang diuji, kedua ujung/titik ukur, dan koneksi ke jalur lain.
- Tentukan apakah pengukuran biasa cukup atau diperlukan teknik pengukuran resistansi rendah yang lebih sesuai.
- Verifikasi instrumen, lead, kontak, rentang dan resolusi; pertimbangkan pengaruh jalur paralel.
- Rekam nilai aktual (bukan hanya label “continuity”), satuan, titik, metode, konfigurasi dan kondisi.
- Jangan menetapkan batas numerik sebelum basis teknis ditentukan.

### 4.2 Pembumian
- Identifikasi sistem elektroda dan hubungan dengan sistem pembumian lain, termasuk kemungkinan jalur paralel.
- Tentukan metode berdasarkan konfigurasi dan tujuan. Fall-of-potential bukan metode otomatis untuk semua instalasi; validasi lokasi elektroda bantu, jarak, kurva/posisi pengukuran, gangguan dan kondisi lapangan.
- Metode clamp-on hanya dipertimbangkan bila konfigurasi jalur loop/parallel grounding yang diperlukan benar-benar ada dan hasilnya relevan; metode ini tidak otomatis mengukur elektroda tunggal yang terisolasi.
- Catat kondisi tanah/permukaan, konfigurasi, titik, diagram/sketsa, instrumen dan data.
- Jangan menganggap hasil satu pengukuran sebagai representasi keseluruhan sistem atau sebagai kriteria tunggal.

### 4.3 Bonding
- Tentukan bonding yang dimaksud dari desain, bukan asumsi bahwa semua metal harus diuji/di-bonding.
- Tentukan objek, titik ukur, jalur paralel, dan kebutuhan isolasi yang aman/diizinkan.
- Rekam hasil dan interpretasi sesuai kriteria sumber; visual koneksi saja tidak membuktikan kontinuitas listrik.

### 4.4 SPD
- Prioritaskan identifikasi jenis, lokasi, status indikator, koneksi, proteksi, dokumentasi dan koordinasi.
- Jangan melakukan pengujian listrik yang berpotensi merusak SPD atau peralatan terkait tanpa prosedur khusus, persyaratan pabrikan, dan pengamanan.
- Catat bila status internal SPD tidak dapat dipastikan melalui pemeriksaan yang tersedia; jangan menyatakan lulus hanya berdasarkan indikator.

## 5. Register kriteria penerimaan — belum dikunci

| ID/parameter | Kriteria kandidat | Sumber yang wajib diverifikasi | Status |
|---|---|---|---|
| B9-01 continuity | Nilai/batas atau kriteria teknis yang relevan untuk segmen yang diuji | Klausul standar, desain dan metode yang disetujui | Pending |
| B9-02 earth system | Kriteria pembumian sesuai sistem, tujuan dan regulasi/standar/design | PER.02/MEN/1989 jo. perubahan; standar edisi applicable; desain | Pending |
| B9-03 bonding | Kriteria continuity/bonding sesuai objek dan design | Klausul standar dan desain | Pending |
| B9-04 SPD | Status, spesifikasi, indikator, proteksi, koordinasi; test criteria bila authorized | Standar SPD/instalasi, manual produsen, desain | Pending |
| B9-05 post-strike | Cakupan pemeriksaan dan trigger uji tambahan | Regulasi, standar, prosedur, risk assessment, design | Pending |
| B3-08 coverage | Kriteria cakupan LPS sesuai metode dan desain yang disahkan | IEC/SNI 62305 bagian/edisi dan calculation/design | Pending |
| B4-07 separation | Perhitungan/criteria separation distance yang applicable | IEC/SNI 62305-3 edisi/klausul, konfigurasi dan perhitungan | Pending |
| B6/B7 bonding-earth | Persyaratan desain, koneksi, pengukuran dan evaluasi | Regulasi, standar, design, metode | Pending |

## 6. Data minimum lembar hasil ukur

Setiap hasil ukur/pengujian wajib mencatat, sejauh applicable:

- ID checklist dan objek/segmen yang diuji;
- lokasi dan identifikasi titik ukur (foto, sketsa atau diagram);
- tanggal/waktu dan kondisi relevan;
- metode, prosedur dan sumber/klausul;
- konfigurasi sistem dan jalur paralel/isolasi yang relevan;
- instrumen, model, serial/ID, rentang/resolusi serta status kalibrasi/verifikasi;
- data aktual, satuan, pengulangan dan kondisi;
- kriteria penerimaan yang ditetapkan sebelum pengujian;
- interpretasi, keterbatasan, deviasi, temuan dan rekomendasi;
- nama/kompetensi personel, reviewer dan tanggal review.

## 7. Format lembar validasi metode dan kriteria

| ID | Parameter/objek | Applicable dan alasan | Sumber/klausul/edisi | Metode/prosedur disetujui | Instrumen/status | Kondisi/titik ukur | Kriteria sebelum uji | Data hasil | Evaluasi/limitasi | Reviewer/keputusan |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

## 8. Temuan validasi awal dan keputusan

1. **Tidak ditetapkan satu metode pembumian universal.** Metode dipilih dan divalidasi berdasarkan konfigurasi, tujuan, kondisi, gangguan dan batas metode.
2. **Nilai 5 ohm belum menjadi pass/fail universal.** Perlu review naskah konsolidasi, applicability, desain, metode dan standar.
3. **Continuity bukan sekadar buzzer.** Identifikasi segmen, jalur paralel, teknik, data dan kriteria.
4. **SPD bukan objek uji megger/hipot secara default.** Metode khusus harus mengikuti sumber teknis dan prosedur yang aman.
5. **Pengukuran tidak berdiri sendiri.** Evaluasi menggabungkan desain, inspeksi, hasil uji, batas akses, data dan kriteria traceable.
6. **Kriteria belum dikunci.** Dokumen standar lengkap/adopsi SNI, klausul dan desain yang applicable harus tersedia untuk reviewer.

## 9. Sumber dan pekerjaan verifikasi lanjutan

Sumber yang telah diidentifikasi dalam dokumen konsolidasi:
- PER.02/MEN/1989 dan Permenaker 31/2015 — naskah konsolidasi, status pasal dan kewenangan masih perlu review.
- IEC 62305-1/-2/-3/-4 edisi 2024 — edisi teridentifikasi, tetapi klausul dan adopsi SNI applicable belum diverifikasi.
- IEC 62561 — part/edisi dan relevansi komponen belum dikunci.
- PUIL/SNI 0225 — bagian dan klausul spesifik untuk parameter yang diuji belum dikunci.
- Manual pabrikan dan dokumen desain/as-built untuk peralatan/sistem yang benar-benar terpasang.

### Tindak lanjut yang masih terbuka
- [ ] Review legal/regulasi konsolidasi dan kewenangan pemeriksaan.
- [ ] Verifikasi adopsi SNI dan edisi IEC/PUIL yang applicable.
- [ ] Verifikasi clause-level dan sumber kriteria untuk setiap parameter.
- [ ] Review dan persetujuan metode/instrumen oleh reviewer teknis.
- [ ] Validasi format data, kondisi, kriteria dan keputusan.
- [ ] Simulasi/ujicoba lembar metode pada contoh konfigurasi nyata sebelum digunakan.

## 10. Status tahap 11/13

Tahap ini menghasilkan kerangka validasi metode dan register kriteria penerimaan serta batas metode. **Tahap 11 belum dianggap selesai** sampai sumber clause-level, kriteria applicable dan metode spesifik ditelaah reviewer, disetujui, dan diuji pada konfigurasi nyata. Dokumen ini belum SOP dan belum menetapkan acceptance criteria final.
