# Audit Struktur dan Identitas Prosedur PTP — Batch 1

> Dokumen kerja audit. Temuan ini berasal dari desk review transkripsi Markdown sumber 139 halaman. PDF asli belum diverifikasi visual; temuan identitas, pagination, tabel, dan OCR belum dinyatakan final.

## 1. Cakupan audit
- Mesin perkakas dan produksi: halaman 3–15.
- Transmisi tenaga mekanik: halaman 49–61.
- Tanur: halaman 70–82.
- Penggerak mula: halaman 105–116.

## 2. Temuan struktur utama

| ID | Segmen | Temuan dari transkripsi | Dampak | Rekomendasi audit |
|---|---|---|---|---|
| PTP-S01 | 3–15 | Sampul/lembar revisi halaman 3 menyatakan 009.8-SOP-CMJ-002 dan judul Mesin Perkakas dan Produksi, tetapi header halaman 4–15 menggunakan 009.8-SOP-CMJ-001 – Penggerak Mula. | Ketidakjelasan identitas controlled document dan risiko isi/header tidak sesuai. | Verifikasi PDF; konsistenkan header, footer, judul, ID, revisi, dan pagination; jangan mengubah nomor tanpa keputusan document control. |
| PTP-S02 | 49–61 | Sampul halaman 49 terindikasi 009.8-SOP-CMJ-003 untuk Transmisi, namun halaman 50–61 header berulang ID 001 Penggerak Mula. | Identitas prosedur transmisi tercampur dengan penggerak mula. | Verifikasi; audit copy-forward dan revisi semua header/footer. |
| PTP-S03 | 70–82 | Halaman 70 mengindikasikan dokumen 004 Tanur, sedangkan halaman 71–82 header berulang ID 001 Penggerak Mula. | Salah identitas dokumen. | Verifikasi PDF; perbaiki header/footer dan rekam keputusan. |
| PTP-S04 | 105–116 | Header ID 001 Penggerak Mula tampak sesuai judul segmen; namun sampul/batas awal dan pagination belum terkonfirmasi. | Masih ada ketidakpastian tentang batas dokumen dan kontrol versi. | Verifikasi sumber visual dan keselarasan ID/revisi. |
| PTP-S05 | Seluruh empat prosedur | Template konten berulang hampir identik: tujuan, scope, referensi, K3, personil, alat, pra-inspeksi, klasifikasi primer/sekunder, pemeriksaan, NDT, running test/load test, pelaporan. | Copy-forward dapat menyebarkan istilah, kriteria, atau metode yang tidak cocok untuk kelompok alat lain. | Bandingkan isi secara item-by-item; tandai konten generik vs kebutuhan khusus kelompok. |
| PTP-S06 | Seluruh empat prosedur | Definisi unsur primer/sekunder menyatakan unsur sekunder bukan tolok ukur kelayakan, sedangkan klasifikasi/penilaian lain tidak menjelaskan cara mengatasi komponen kritis yang dikategorikan sekunder. | Kesimpulan dapat terlalu simplistik dan tidak konsisten dengan risk/functional assessment. | Audit basis klasifikasi dan keputusan; jangan gunakan label primer/sekunder sebagai aturan universal sebelum definisi dan acceptance basis diperjelas. |
| PTP-S07 | Seluruh empat prosedur | Klaim pemeriksaan paling lama 1 tahun dan pengujian paling lama 5 tahun muncul dalam template; applicability belum dibuktikan per jenis pesawat dan kondisi. | Interval bisa disalahgunakan sebagai universal. | Validasi terhadap regulasi yang berlaku dan jenis equipment; hilangkan klaim generik jika tidak memiliki dasar yang sesuai. |
| PTP-S08 | Seluruh empat prosedur | ITP, JSA, checklist, survey lokasi, dan workflow ditampilkan sebagai tahapan, namun dokumen dan output belum selalu dijelaskan secara konsisten. | Risiko workflow tidak terimplementasi, form yang dirujuk tidak terkendali atau duplikatif. | SOP induk mengatur alur; tiap artefak memiliki ID, revisi, owner, output, cross-reference dan status. |
| PTP-S09 | Seluruh empat prosedur | Metode DPT/MT, running test, load test, pengukuran dan penilaian disajikan dalam template yang tampak berulang, sementara basis parameter/acceptance belum dipetakan spesifik per equipment. | Metode atau pengujian berpotensi tidak relevan, tidak aman atau tidak cukup. | Tautkan metode ke equipment, manual/design, standard, regulatory requirement, risk dan kompetensi; conditional test disertai basis. |
| PTP-S10 | Seluruh empat prosedur | Terminologi/typo, ejaan, numbering dan label komponen tampak tidak konsisten dalam transkripsi. | Ambiguitas pelaksanaan dan rekaman. | Koreksi editorial setelah cek visual, dengan log koreksi; tidak mengubah substansi tanpa verifikasi. |

## 3. Struktur hasil yang disarankan (belum ditetapkan final)

### SOP induk bidang PTP
- Tujuan, ruang lingkup, definisi, referensi dan tanggung jawab.
- Persiapan, peninjauan dokumen, identifikasi unit dan survey lokasi.
- Penyusunan/peninjauan ITP, checklist dan JSA dengan kontrol dokumen.
- Pengamanan, koordinasi pemilik/operator, isolasi energi sesuai kebutuhan, dan batas penghentian.
- Pelaksanaan pemeriksaan, pengukuran dan pengujian berdasarkan metode yang dipilih dan applicability.
- Pengelolaan temuan, kriteria/disposition, pelaporan, rekomendasi, rekaman dan document control.

### Artefak pendukung (dipisahkan)
- ITP spesifik kelompok atau equipment.
- Checklist/form rekaman pemeriksaan dan pengujian.
- JSA yang task-specific.
- Instruksi/metode teknis bila diperlukan.
- Register audit discrepancy dan sumber (dokumen kerja terpisah).

## 4. Keputusan yang belum boleh diambil
1. Nomor dokumen 001/002/003/004 belum direalokasi atau diubah.
2. Interval pemeriksaan/pengujian belum ditetapkan ulang.
3. Load test, NDT, running test, nilai pengukuran dan acceptance criteria tidak diubah dalam audit ini.
4. Segmentasi halaman dan boundaries belum dianggap verified.
5. Kesimpulan teknis atau kelayakan per equipment tidak ditetapkan dari template generik.

## 5. Langkah selanjutnya
- [ ] Verifikasi PDF asli secara visual terhadap sampul, header/footer, pagination, tabel, gambar dan halaman batas.
- [ ] Perbandingan template prosedur empat kelompok dan tandai konten copy-forward.
- [ ] Inventaris detail formulir/checklist halaman 16–46, 62–67, 83–102, 117–136 dan JSA.
- [ ] Audit ITP dengan applicability dan sumber criteria.
- [ ] Setelah audit dan batas artefak tervalidasi, susun SOP induk PTP bersih.

## 6. Status
Audit Batch 1 berbasis transkripsi selesai sebagai dokumen kerja. Verifikasi PDF visual dan keputusan technical/document-control masih pending.
