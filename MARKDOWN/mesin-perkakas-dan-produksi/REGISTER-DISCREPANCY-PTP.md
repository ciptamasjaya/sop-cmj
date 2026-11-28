# Register Discrepancy dan Verifikasi Rekonstruksi PTP

> Dokumen kerja audit; bukan SOP atau keputusan teknis final. Temuan bersumber dari desk review transkripsi Markdown dan regulasi. Semua temuan yang memerlukan pemeriksaan PDF asli ditandai belum terverifikasi.

## Prinsip pencatatan
- Catat masalah dan risiko tanpa mengubah nilai, kriteria, frekuensi, atau metode dari sumber.
- Bedakan kesalahan transkripsi, konflik identitas, masalah desain dokumen, dan pertanyaan teknis.
- Tutup item hanya setelah sumber visual, referensi normatif/teknis, dan/atau SME memvalidasi sesuai kebutuhan.
- Pemetaan halaman di sini sementara, merujuk penanda halaman transkripsi.

## Register

| ID | Halaman (sementara) | Jenis | Temuan awal | Risiko / dampak | Tindakan verifikasi / keputusan | Status |
|---|---:|---|---|---|---|---|
| PTP-D001 | 1–2 | ITP / applicability | ITP mesin perkakas mencakup pengukuran, NDT, fungsi dan load test; frekuensi/coverage serta kriteria tidak tampak ditetapkan spesifik per tipe mesin. | Uji tidak relevan, parameter atau penerimaan tidak berbasis desain, risiko keselamatan/ketidakabsahan hasil. | Petakan setiap item ke jenis mesin, regulasi, manual/desain, metode, acceptance basis, titik hold/witness/review; pertahankan data sumber hingga validasi. | Terbuka |
| PTP-D002 | 3–15 | Identitas / struktur | Sampul halaman 3 menunjukkan dokumen 002 Mesin Perkakas dan Produksi, tetapi halaman 4–15 transkripsi memuat header 001 Penggerak Mula. | Salah identitas, kontrol dokumen dan atribusi isi. | Verifikasi PDF halaman demi halaman; rekonstruksi header/footer, ID, judul, revisi, nomor halaman, daftar isi. | Belum terverifikasi PDF |
| PTP-D003 | 4–15 | Isi / cakupan | Prosedur umum memakai klasifikasi primer/sekunder; kriteria primer dan secondary tidak diuraikan sebagai acceptance criteria yang terukur per jenis mesin. | Penilaian laik/layak dapat subjektif atau tidak konsisten. | Definisikan indikator, basis teknis, disposition dan pembatasan; jangan menjadikan klasifikasi generik sebagai acceptance rule tanpa basis. | Terbuka |
| PTP-D004 | 4–15 | Kriteria / test | Teks menyebut pemeriksaan berkala paling lama 1 tahun dan pengujian paling lama 5 tahun, serta load test maksimum; dasar dan applicability untuk semua jenis mesin belum diverifikasi. | Interval atau test tidak sesuai jenis/ketentuan yang berlaku. | Validasi pasal, jenis pesawat, kondisi, riwayat dan ketentuan yang relevan; jangan generalisasikan. | Terbuka |
| PTP-D005 | 10–12 (indikatif) | NDT / metode | Transkripsi DPT memberi dwell time 5–30 menit dan developer 10–30 menit; MT juga terindikasi. Nilai/metode tidak boleh dianggap universal. | Hasil tidak valid akibat prosedur tidak sesuai produk, material, sistem consumable atau instruksi. | Verifikasi prosedur tertulis, product instructions, metode/standard, kompetensi, kondisi permukaan, pencahayaan dan acceptance. | Terbuka |
| PTP-D006 | 16–46 | Form / JSA | Segmen checklist dan JSA terindikasi beragam, namun identitas, batas, dan relasi form belum dipetakan per lembar. | Rekaman tercampur, form salah digunakan atau JSA tidak sesuai task. | Inventarisasi per halaman/form: kode, judul, revisi, field, applicability, hubungan ke prosedur, status obsolete/duplicate. | Belum terverifikasi PDF |
| PTP-D007 | 47–67 | Transmisi tenaga mekanik | ITP segmen 47–48 dan identitas 003 halaman 49; prosedur/checklist terindikasi header 001; form/JSA 62–67. | Konflik identitas dan kemungkinan salinan prosedur; test generik. | Konfirmasi PDF; audit header, scope transmisi, checklist, form, JSA, dan parameter khusus. | Belum terverifikasi PDF |
| PTP-D008 | 68–102 | Tanur | ITP, sampul 004, prosedur/checklist dan form/JSA terindikasi; header prosedur kemungkinan konflik; parameter furnace berisiko tinggi. | Salah identitas, inspeksi tidak fokus pada desain/jenis tanur, kondisi operasi, refractory, fuel/gas, interlock. | Verifikasi batas PDF; identifikasi jenis tanur, sistem bahan bakar/pemanas, ventilasi, refractory, safety interlocks, test dan criteria per desain. | Belum terverifikasi PDF |
| PTP-D009 | 103–139 | Penggerak mula | ITP diesel, prosedur/form/JSA terindikasi; identitas segmen dan overlap JSA belum jelas. | Prosedur generik diterapkan pada tipe engine berbeda, rekaman/identitas rancu. | Konfirmasi halaman, ID, cakupan (engine/prime mover), test/load-test criteria, JSA dan form. | Belum terverifikasi PDF |
| PTP-D010 | 1–139 | Struktur / kontrol dokumen | Transkripsi 139 halaman tampak menggabungkan ITP, prosedur, form/checklist dan JSA lintas empat kelompok PTP. | Satu file transkripsi dianggap SOP tunggal; artefak dan controlled document bercampur. | Rekonstruksi dengan source inventory; pemisahan dokumen hasil hanya setelah batas terverifikasi, dan hubungan lintas dokumen dilacak. | Terbuka |
| PTP-D011 | 1–139 | OCR / source fidelity | Transkripsi tidak membuktikan fidelitas tabel, diagram, angka, tulisan tangan, header/footer atau pagination. | Data teknis salah atau hilang saat rekonstruksi. | Visual check PDF untuk semua halaman kritis dan sampling menyeluruh; catat mismatch dan koreksi OCR dengan bukti. | Belum terverifikasi PDF |
| PTP-D012 | 1–139 | Regulatory mapping | Permenaker 38/2016 membagi bidang menjadi penggerak mula, mesin perkakas dan produksi, transmisi tenaga mekanik, dan tanur. Segmentasi sumber perlu direkonsiliasi dengan empat kelompok ini. | Peta/struktur hasil tidak selaras dengan ruang lingkup regulasi. | Gunakan empat kelompok sebagai framework; mapping setiap artefak, bukan hanya asumsi rentang halaman. | Kerangka ditetapkan; mapping belum |

## Prioritas batch verifikasi berikutnya
1. Verifikasi PDF sumber visual, mulai dari identitas dan batas segmen (PTP-D002, D006–D009).
2. Rekonsiliasi struktur sumber ke empat kelompok PTP dan inventaris setiap artefak.
3. Audit ITP dan kriteria pengujian, terutama load test, NDT, safety-device dan parameter lingkungan.
4. Rekonstruksi naskah SOP induk dan artefak pendukung secara terpisah setelah batas sumber terbukti.

## Referensi regulasi
- Permenaker No. 38 Tahun 2016 tentang K3 Pesawat Tenaga dan Produksi: https://jdih.kemnaker.go.id/peraturan/detail/1430/peraturan-menteri-ketenagakerjaan-nomor-38-tahun-2016
- Naskah PDF JDIH: https://jdih.kemnaker.go.id/asset/data_puu/permen_38_2016.pdf

