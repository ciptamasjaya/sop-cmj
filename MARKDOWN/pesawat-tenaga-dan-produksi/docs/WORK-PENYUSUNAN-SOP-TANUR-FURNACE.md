# Dokumen Kerja — Penyusunan SOP Riksa Uji Tanur (Furnace)

> Dokumen ini mencatat rekonstruksi, sumber, keputusan editorial, discrepancy, dan validasi terbuka. **Bukan SOP, bukan ITP, bukan checklist, bukan JSA, dan bukan instruksi operasional.** Materi kerja tetap terpisah dari naskah SOP di folder `../sop/`.

## 1. Tujuan dan batas pekerjaan

Menyusun draft SOP khusus riksa uji tanur sebagai turunan SOP Payung PTP. Pekerjaan menggabungkan hasil rekonstruksi prosedur, ITP, form/checklist, dan JSA yang telah dicatat dalam dokumen kerja Batch 7–10, tanpa memindahkan catatan audit/OCR ke dalam SOP.

## 2. Sumber internal yang ditinjau

Sumber utama:
- `../source/SOP-BIDANG-PTP.md`, halaman 68–69: ITP/perencanaan pemeriksaan dan pengujian.
- Halaman 70–82: sampul, prosedur, alur pemeriksaan, metode DPT/MT yang tercantum, uji fungsi, load test, dan paska-inspeksi.
- Halaman 83–99: form/checklist Blast Furnace, Basic Oxygen Furnace, Electric Arc Furnace, dan Reheater Furnace.
- Halaman 100–102: JSA pemeriksaan dan pengujian tanur.
- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`: prinsip umum, kewenangan, pengendalian metode dan kriteria.
- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md` dan `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`: pola struktur SOP khusus.

Dokumen kerja rekonstruksi yang digunakan:
- `WORK-REKONSTRUKSI-PROSEDUR-TANUR-BATCH-7.md`
- `WORK-REKONSTRUKSI-ITP-TANUR-BATCH-8.md`
- `WORK-REKONSTRUKSI-FORM-CHECKLIST-TANUR-BATCH-9.md`
- `WORK-REKONSTRUKSI-JSA-TANUR-BATCH-10.md`

## 3. Identitas dan discrepancy sumber

1. Sampul halaman 70 menunjukkan kode `009.8-SOP-CMJ-004`, judul prosedur tanur, revisi 005, dan tanggal efektif 12 Desember 2024 menurut OCR.
2. Header halaman isi 71–82 berulang menyebut `009.8-SOP-CMJ-001 Pesawat Tenaga dan Produksi – Penggerak Mula`, walaupun isi membahas tanur. Tidak disalin sebagai identitas SOP hasil rekonstruksi.
3. Tabel ITP halaman 68–69 mengalami kerusakan alignment OCR. Kolom peran, frekuensi, referensi, dan tanda H/W/I/RE/P/A/V belum dapat dipastikan.
4. ITP halaman 68 menyebut dokumen pendukung “Checklist Pemeriksaan Motor Diesel”; kemungkinan copy-paste/ketidaksesuaian belum dibuktikan.
5. Halaman 69 memuat teks OCR “debu dan karbon di sekitar taur pengenal”; pembacaan yang benar harus diverifikasi visual.
6. Halaman 83–99 memuat form checklist beberapa tipe tanur, tetapi halaman 85–86 mengandung item transmisi tenaga mekanik yang tampak tidak sesuai dengan form Blast Furnace. Segmentasi dan susunan halaman harus diperiksa pada PDF.
7. Tabel kelistrikan pada beberapa form checklist terfragmentasi/tidak terbaca utuh oleh OCR. Nilai atau kolom tidak boleh direkonstruksi dengan tebakan.
8. JSA halaman 100–102 memuat beberapa teks OCR yang tidak pasti, termasuk istilah “Ketel Pack”, item peralatan ke-12, dan detail persetujuan.

## 4. Dasar regulasi yang ditinjau

- Permenaker 38 Tahun 2016 BAB VII Pasal 93–109 menjadi acuan teknis utama untuk klasifikasi dan persyaratan tanur.
- Pasal 93 menguraikan definisi dan jenis tanur.
- Pasal 94–98 mencakup sistem pendinginan, proteksi pencemaran, akses/platform/tangga, pencegahan benda jatuh, pagar/toeboard, cerobong, dan lantai pelat.
- Pasal 99 mengatur pintu tanur, counterweight, kabel dan pencegahan jatuhnya pintu.
- Pasal 100–101 mengatur pipa gas/bahan bakar, automatic shut-off dan explosion safety; Pasal 102 pengendalian terpusat/jarak jauh.
- Pasal 103–109 mengatur pemeriksaan pra-operasi oleh operator, penyalaan burner, larangan berdiri di depan pintu saat penyalaan, batas suhu masuk ruang tanur, APD, pengawasan operator, dan informasi sistem kendali.
- JDIH Kemnaker mencatat Permenaker 38/2016 berstatus berlaku. Database BPK mencatat pencabutan sebagian oleh Permenaker 11/2026 pada Pasal 1 angka 2, Pasal 137, Pasal 138 dan Pasal 143; Permenaker 11/2026 diubah dengan Permenaker 15/2026. Review legal perlu memeriksa naskah resmi dan status konsolidasi sebelum pengesahan.

Sumber resmi:
- JDIH Kemnaker, Permenaker 38/2016: https://jdih.kemnaker.go.id/peraturan/detail/1430/peraturan-menteri-ketenagakerjaan-nomor-38-tahun-2016
- PDF resmi: https://jdih.kemnaker.go.id/asset/data_puu/permen_38_2016.pdf
- Database BPK, Permenaker 38/2016: https://peraturan.bpk.go.id/Details/146207/permenaker-no-38-tahun-2016
- Database BPK, Permenaker 11/2026: https://peraturan.bpk.go.id/Details/351282/permenaker-no-11-tahun-2026
- Database BPK, Permenaker 15/2026: https://peraturan.bpk.go.id/Details/359270/permenaker-no-15-tahun-2026

## 5. Keputusan rekonstruksi dan penyusunan

1. Naskah prosedur hasil rekonstruksi ditempatkan pada `../sop/SOP-RIKSA-UJI-TANUR-FURNACE.md`; catatan proses, discrepancy dan validasi tetap di `docs/`.
2. Scope SOP mengikuti jenis tanur pada Pasal 93, tetapi metode dan checklist harus dibedakan menurut tipe, desain, proses, dan konfigurasi.
3. Ketentuan regulasi yang spesifik terhadap tanur (terutama Pasal 94–109) dipetakan ke bagian inspeksi konstruksi, akses, pendinginan, cerobong, pintu, pipa bahan bakar, kontrol, operasi dan keselamatan.
4. Batas masuk ruang tanur lebih dari 50 °C pada Pasal 106 ditulis sebagai ketentuan regulasi; pengecualian darurat tidak diperlakukan sebagai metode inspeksi rutin.
5. Angka interval pemeriksaan 1 tahun/pengujian 5 tahun dari prosedur sumber tidak diadopsi sebagai ketentuan universal karena dasar dan applicability belum dibuktikan.
6. Uji beban 25–100%, tahapan 0–25%, 50–75%, 100%, serta durasi 10–30 menit dari transkripsi tidak diadopsi sebagai prosedur generik. Kelayakan uji harus dibuktikan untuk jenis tanur, proses, OEM, risk assessment, test plan dan kriteria.
7. NDT, uji refractory, pengukuran grounding, temperatur, getaran, kebisingan, pencahayaan, dan pengujian safety device dipilih berdasarkan scope, metode, kompetensi, dan kriteria; bukan paket wajib setiap unit.
8. Istilah primer/sekunder dalam sumber tidak otomatis menjadi keputusan laik/tidak laik. Klasifikasi harus berdasarkan regulasi, desain, bahaya dan kriteria yang disetujui.
9. Peran CMJ, pemilik/pengelola, operator, teknisi, pemeriksa, dan personel spesialis dibedakan. SOP tidak mengambil alih kewenangan instansi pemerintah atau tanggung jawab operasi pemilik/pengelola.
10. ITP, checklist per jenis tanur, JSA, prosedur NDT, lembar ukur dan test record tetap menjadi dokumen terkendali yang terpisah.

## 6. Risiko teknis yang memerlukan review SME

- Combustion safety: burner management, purge, ignition sequence, flame failure, gas train, shut-off valve, explosion relief, dan remote shutdown.
- Fuel/process hazards: jenis bahan bakar/gas, tekanan, flow, kebocoran, gas beracun/asfiksian, oxygen enrichment, dan atmosfer berbahaya.
- Refractory dan shell integrity: hot spot, shell deformation, refractory loss, spalling, cracking, corrosion, dan thermal damage.
- Cooling system: loss of flow, leak, water ingress ke area panas, alarm/trip, redundancy, dan response.
- Electrical hazards: transformer, electrode, busbar, high current, stored energy, grounding, interlock, dan arc flash.
- Mechanical hazards: furnace door/counterweight, tilt/charging, conveyor, hydraulic/pneumatic, lifting/access dan dropped objects.
- Exhaust/environment: duct, stack, dust collector, fume, particulate dan batas antara riksa uji K3 dengan pengujian emisi.
- Confined space, work at height, hot work, rescue dan emergency response jika applicable.

Daftar ini bukan klaim bahwa semua bahaya ada pada setiap tanur; applicability harus dinilai per unit dan aktivitas.

## 7. Validasi terbuka

- [ ] Verifikasi visual PDF sumber halaman 68–102: header/footer, identitas, revisi, tabel ITP, diagram alur, form, tabel listrik, dan JSA.
- [ ] Selesaikan konflik identitas sampul 009.8-SOP-CMJ-004 dengan header isi 009.8-SOP-CMJ-001.
- [ ] Pastikan apakah checklist halaman 85–86 memang tersisip/bercampur dengan form Blast Furnace atau terjadi kesalahan segmentasi OCR.
- [ ] Verifikasi teks dan alignment ITP, termasuk “Checklist Pemeriksaan Motor Diesel”, “debu dan karbon”, kolom frekuensi dan H/W/I/RE/P/A/V.
- [ ] Verifikasi tabel listrik, field data teknik, satuan, simbol, dan batas form pada halaman 83–99.
- [ ] Verifikasi JSA halaman 100–102, istilah PPE, daftar alat, penyusun, reviewer, dan approval.
- [ ] Review SME untuk masing-masing jenis: blast furnace, BOF, EAF, reheating furnace, kiln dan oven sesuai lingkup layanan aktual.
- [ ] Tetapkan basis pemeriksaan shell, refractory, weld, pipa bahan bakar/gas, cooling circuit, chimney, burner/BMS dan instrumentasi.
- [ ] Tetapkan metode NDT, coverage, sampling, acceptance criteria dan kompetensi personel.
- [ ] Review kebutuhan serta prosedur uji fungsi, trip/interlock, running test dan performance test untuk masing-masing tipe.
- [ ] Verifikasi status hukum, tata cara administrasi, kewenangan dan ketentuan pengawasan terkini bersama reviewer legal.
- [ ] Susun ITP, checklist per tipe tanur, JSA, test procedure dan form hasil ukur terkendali secara terpisah.
- [ ] Lakukan validasi lapangan dan persetujuan formal sebelum SOP digunakan.

## 8. Status

Draft SOP disusun berdasarkan desk review terhadap transkripsi Markdown/OCR dan dokumen kerja yang tersedia. PDF asli belum diverifikasi visual pada tahap ini. Dokumen belum menjalani final legal review, SME review, validasi lapangan, atau persetujuan formal. Karena itu SOP dan dokumen pendukung hasil rekonstruksi tidak boleh digunakan sebagai instruksi operasional terkendali sebelum seluruh persyaratan tersebut dipenuhi.
