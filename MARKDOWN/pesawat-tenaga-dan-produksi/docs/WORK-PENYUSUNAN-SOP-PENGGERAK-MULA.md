# Dokumen Kerja — Penyusunan SOP Riksa Uji Penggerak Mula

> Dokumen ini mencatat sumber, rekonstruksi, discrepancy, keputusan editorial, dan validasi terbuka. **Bukan SOP, bukan ITP, bukan checklist, bukan JSA, dan bukan instruksi operasional.** Materi kerja tetap terpisah dari naskah SOP di folder `../sop/`.

## 1. Tujuan dan batas pekerjaan

Menyusun draft SOP khusus riksa uji Penggerak Mula sebagai turunan SOP Payung PTP. Pekerjaan menggabungkan rekonstruksi ITP, prosedur, form/checklist lima kelompok unit, dan JSA dari dokumen kerja Batch 11–14. Catatan OCR, discrepancy, keputusan editorial, dan validasi tetap berada dalam dokumen kerja ini; tidak dipindahkan menjadi instruksi operasional.

## 2. Sumber internal yang ditinjau

Sumber utama:
- `../source/SOP-BIDANG-PTP.md`, halaman 103–104: ITP riksa uji Penggerak Mula.
- Halaman 105–116: identitas dan prosedur riksa uji Penggerak Mula.
- Halaman 117–121: form/checklist motor diesel.
- Halaman 122–125: form/checklist turbin uap.
- Halaman 126–130: form/checklist turbin gas.
- Halaman 131–133: form/checklist turbin air.
- Halaman 134–136: form/checklist turbin angin.
- Halaman 137–139: JSA pemeriksaan dan pengujian Penggerak Mula.
- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`: prinsip umum, kewenangan, pengendalian metode dan kriteria.
- SOP khusus mesin perkakas, transmisi mekanik, dan tanur sebagai acuan konsistensi struktur.

Dokumen kerja rekonstruksi yang digunakan:
- `WORK-REKONSTRUKSI-ITP-PENGGERAK-MULA-BATCH-11.md`
- `WORK-REKONSTRUKSI-SOP-PENGGERAK-MULA-BATCH-12.md`
- `WORK-REKONSTRUKSI-FORM-CHECKLIST-PENGGERAK-MULA-BATCH-13.md`
- `WORK-REKONSTRUKSI-JSA-PENGGERAK-MULA-BATCH-14.md`

## 3. Identitas dan discrepancy sumber

1. Halaman 105 menunjukkan ID `009.8-SOP-AAT-001`, sedangkan header halaman 106–116 berulang menyebut `009.8-SOP-CMJ-001`. Identitas terkendali tidak ditetapkan dari OCR.
2. ITP halaman 103–104 memiliki alignment kolom role, kategori H/W/I/RE/P/A/V, dan frekuensi yang tidak utuh. Angka “1/2/3” tidak ditafsirkan sebagai interval kalender atau frekuensi universal.
3. Prosedur halaman 107 menyebut pemeriksaan paling lama 1 tahun dan pengujian paling lama 5 tahun. Klaim interval tersebut belum diadopsi sebagai ketentuan umum dan memerlukan validasi regulasi.
4. Prosedur halaman 108 membagi unsur primer/essential dan sekunder/non-essential, serta menghubungkan unsur primer dengan keputusan kelaikan. Definisi tersebut tidak diadopsi sebagai sistem klasifikasi engineering universal tanpa review.
5. Halaman 112–114 memuat prosedur DPT dan MT. Bagian MT memiliki pernyataan arah medan magnet terhadap cacat yang tidak tepat/ambigu dalam OCR; dwell/developer time DPT juga bergantung pada prosedur, material, produk dan kondisi. Tidak disalin menjadi instruksi NDT operasional.
6. Halaman 115–116 menyebut load test 25%, 50–75%, 100% dan durasi 10–30 menit. Angka tersebut adalah isi sumber, bukan parameter yang tervalidasi untuk semua jenis penggerak mula.
7. Form/checklist halaman 117–136 terdiri atas lima jenis: motor diesel, turbin uap, turbin gas, turbin air, dan turbin angin. Terdapat tabel listrik yang rusak OCR, item lintas tipe/copy-paste, serta istilah teknis yang perlu diverifikasi.
8. Checklist motor diesel memuat data generator dan item pengujian yang memerlukan penentuan batas scope antara penggerak mula dan generator.
9. Form turbin uap memuat field perhitungan pondasi, piping, dan NDT dengan satuan/referensi yang tidak seluruhnya terbaca.
10. Form turbin gas memuat item blade, exhaust, refractory/thermal shock dan kontrol yang perlu validasi SME serta applicability.
11. Form turbin air memuat item yang tampak berasal dari sistem pembakaran/komponen lain; kemungkinan copy-paste belum dibuktikan secara visual.
12. Form turbin angin memuat item hub, yaw/pitch, hydraulic, brake, locking pin dan akses; terminologi OCR dan cakupan pemeriksaan ketinggian perlu validasi.
13. JSA halaman 137–139 menggabungkan MT dan PT dalam satu langkah, tetapi uraian bahaya berfokus pada penetrant/remover. Kontrol isolasi energi, start tak terduga, bahaya bahan bakar/gas buang, bagian berputar, uji beban, dan pekerjaan ketinggian tidak tampak lengkap dalam OCR.
14. JSA menyebut respons mematikan mesin secara manual ketika safety device gagal. Tindakan tersebut tidak dapat dijadikan kontrol universal; harus dikaji sesuai skenario dan desain unit.
15. Identitas kode JSA `JSA-PTP/CMJ/03/2025`, nama, alamat, daftar APD, dan kolom alat yang tidak terbaca harus dicocokkan dengan PDF.

## 4. Dasar regulasi yang ditinjau

Permenaker 38 Tahun 2016 BAB IV Pasal 29–37 menjadi dasar teknis khusus Penggerak Mula:
- Pasal 29: definisi Penggerak Mula dan jenis yang termasuk di dalamnya.
- Pasal 30: fondasi terpisah dari bangunan tempat kerja.
- Pasal 31: daya yang dihasilkan tidak melebihi kapasitas.
- Pasal 32: persyaratan bejana tekanan untuk motor bakar dengan starting menggunakan tenaga kempa/udara; larangan penggunaan oksigen murni.
- Pasal 33: perlindungan roda gaya dan bagian bergerak.
- Pasal 34: regulator dan penghenti otomatis apabila regulator gagal.
- Pasal 35: pembatas kecepatan dan penghenti darurat dengan sakelar jarak jauh dari tempat aman.
- Pasal 36: cerobong dan pembuangan gas buang yang aman serta tidak menyebabkan pencemaran.
- Pasal 37: sistem kendali memberi informasi operasi secara langsung dan akurat.

Ketentuan umum PTP yang juga relevan ditinjau pada Pasal 4–16, Pasal 18, Pasal 21–28, dan ketentuan personel Pasal 110–115 sesuai scope dan status hukum terkini.

JDIH Kemnaker mencatat Permenaker 38 Tahun 2016 berstatus berlaku. Database BPK mencatat pencabutan sebagian oleh Permenaker 11 Tahun 2026 pada Pasal 1 angka 2, Pasal 137, Pasal 138, dan Pasal 143; Permenaker 11 Tahun 2026 diubah dengan Permenaker 15 Tahun 2026. Review legal tetap harus memeriksa naskah resmi dan status konsolidasi sebelum pengesahan.

Sumber resmi:
- JDIH Kemnaker, Permenaker 38/2016: https://jdih.kemnaker.go.id/peraturan/detail/1430/peraturan-menteri-ketenagakerjaan-nomor-38-tahun-2016
- PDF resmi: https://jdih.kemnaker.go.id/asset/data_puu/permen_38_2016.pdf
- Database BPK, Permenaker 38/2016: https://peraturan.bpk.go.id/Details/146207/permenaker-no-38-tahun-2016
- Database BPK, Permenaker 11/2026: https://peraturan.bpk.go.id/Details/351282/permenaker-no-11-tahun-2026
- Database BPK, Permenaker 15/2026: https://peraturan.bpk.go.id/Details/359270/permenaker-no-15-tahun-2026

## 5. Keputusan rekonstruksi dan penyusunan

1. Naskah SOP khusus ditempatkan di `../sop/SOP-RIKSA-UJI-PENGGERAK-MULA.md`; catatan rekonstruksi, discrepancy, dan validasi tetap di `docs/`.
2. Scope mengikuti kelompok Penggerak Mula dalam Pasal 29, dengan pembedaan metode untuk motor bakar, turbin uap, turbin gas, turbin air, turbin angin, dan tipe lain yang applicable.
3. Ketentuan Pasal 30–37 dipetakan ke pemeriksaan pondasi, kapasitas, bejana tekanan starting, flywheel/rotating parts, regulator, overspeed/emergency stop, exhaust, dan control system.
4. Persyaratan umum PTP terkait alat pengaman/perlindungan, tombol penggerak/penghenti, fondasi, nameplate, instalasi listrik/pembumian, pemeriksaan pra-operasi, dan LOTO saat perbaikan dipertimbangkan sesuai applicability.
5. Interval 1 tahun/5 tahun dari prosedur sumber tidak diadopsi sebagai aturan universal karena perlu validasi regulasi dan konteks.
6. Frekuensi “1/2/3” pada ITP tidak diartikan sebelum tabel asli dan legendanya diverifikasi.
7. Load test 25–100%, tahapan dan durasi 10–30 menit tidak diadopsi sebagai prosedur generik. Uji harus mempunyai basis, metode, safe operating envelope, instrumentasi, kriteria dan persetujuan.
8. Pengukuran putaran diesel, getaran, pembumian, kelistrikan, kebisingan, pencahayaan, temperatur, tekanan, flow dan pengujian safety device dipilih berdasarkan tipe, scope, risiko dan kompetensi.
9. Prosedur DPT/MT sumber tidak disalin sebagai instruksi NDT operasional. Metode, arah magnetisasi, dwell time, developer time, coverage, acceptance criteria dan keselamatan memerlukan prosedur NDT tervalidasi.
10. Checklist per tipe diperlakukan sebagai sumber data rekonstruksi, bukan daftar item wajib atau kriteria lulus universal.
11. JSA generik sumber tidak dipakai langsung. JSA operasional harus spesifik unit, lokasi, metode, sumber energi, bahaya proses, personel, isolasi energi, komunikasi, dan emergency response.
12. Peran CMJ, pemilik/pengelola, operator, teknisi, pemeriksa, dan personel spesialis dibedakan. SOP tidak mengambil alih kewenangan instansi pemerintah atau tanggung jawab operasi pemilik/pengelola.
13. ITP, checklist per tipe, JSA, prosedur NDT, lembar ukur, dan test record tetap menjadi dokumen terkendali yang terpisah.

## 6. Risiko teknis yang memerlukan review SME

- Motor bakar: fuel system, starting, governor, overspeed, lubrication, cooling, exhaust, crankcase, flywheel, dan generator interface.
- Turbin uap: steam admission, pressure/temperature, condensate/drain, rotor/blade, bearing, gland/seal, lubrication, governor, overspeed dan trip.
- Turbin gas: intake/compressor, combustion, fuel train, turbine hot section, exhaust, fire/gas detection, enclosure ventilation, trip dan control.
- Turbin air: hydraulic system, spiral casing, runner, guide vane, governor, bearing, leakage, cavitation/erosion, generator dan interface waterway.
- Turbin angin: tower/foundation, blade/hub, yaw/pitch, brake, overspeed, nacelle, gearbox/direct drive, lightning, access/rescue dan weather limits.
- Rotating equipment: alignment, balancing, vibration, bearing, seal, coupling, fatigue, overspeed dan fragment hazard.
- Electrical: generator, transformer, excitation, battery, starter, panel, grounding, protection dan stored energy.
- Combustion/fuel/exhaust: kebocoran, kebakaran/ledakan, gas buang, CO, atmosfer berbahaya dan pencemaran.
- NDT: pemilihan metode, material, coverage, magnetisasi, penetrant system, personel dan acceptance criteria.
- Load/performance test: load bank/plant load, overspeed, thermal limit, fuel/steam/water conditions, emergency stop, abort criteria dan emergency response.

Daftar ini bukan klaim bahwa seluruh bahaya terdapat pada setiap unit; applicability harus dinilai per unit dan aktivitas.

## 7. Validasi terbuka

- [ ] Verifikasi visual PDF sumber halaman 103–139: header/footer, identitas, revisi, tanggal, tabel ITP, diagram, form/checklist, tabel listrik, dan JSA.
- [ ] Selesaikan konflik identitas halaman 105 `009.8-SOP-AAT-001` dengan header halaman 106–116 `009.8-SOP-CMJ-001`.
- [ ] Verifikasi alignment ITP, legenda H/W/I/RE/P/A/V, role M/T/O, dan makna frekuensi 1/2/3.
- [ ] Verifikasi dasar hukum klaim interval 1 tahun/5 tahun sebelum menetapkan interval pemeriksaan/pengujian.
- [ ] Verifikasi definisi unsur primer/sekunder dan decision logic kelayakan.
- [ ] Review SME motor bakar, turbin uap, turbin gas, turbin air, dan turbin angin sesuai lingkup layanan aktual.
- [ ] Tetapkan metode dan kriteria pemeriksaan pondasi, rotating components, blade, rotor, bearing, shaft, casing, weld, piping, dan komponen lain.
- [ ] Review prosedur DPT/MT, termasuk orientasi medan, consumable, waktu, coverage, demagnetisasi bila diperlukan, acceptance criteria dan kompetensi.
- [ ] Tetapkan kebutuhan pengujian governor, overspeed trip, emergency stop, alarm, interlock, generator, sistem bahan bakar, pelumasan dan pendinginan.
- [ ] Tetapkan metode running/performance/load test, instrumentasi, batas aman, kapasitas beban, abort criteria dan emergency response untuk masing-masing tipe.
- [ ] Verifikasi tabel kelistrikan dan field checklist yang rusak OCR; koreksi item copy-paste antarform setelah bukti visual tersedia.
- [ ] Review JSA per tipe unit dan aktivitas, termasuk LOTO, start tak terduga, energi tersimpan, bahaya proses, ketinggian, rescue, serta bahan kimia NDT.
- [ ] Verifikasi status hukum, kewenangan, tata cara administrasi dan persyaratan personel bersama reviewer legal.
- [ ] Susun ITP, checklist per tipe, JSA, prosedur NDT, test procedure dan form hasil ukur terkendali secara terpisah.
- [ ] Lakukan validasi lapangan dan persetujuan formal sebelum SOP digunakan.

## 8. Status

Draft SOP disusun berdasarkan desk review terhadap transkripsi Markdown/OCR dan dokumen kerja Batch 11–14. PDF asli belum diverifikasi visual pada tahap ini. Dokumen belum menjalani final legal review, SME review, validasi lapangan, atau persetujuan formal. Karena itu SOP dan dokumen pendukung hasil rekonstruksi tidak boleh digunakan sebagai instruksi operasional terkendali sebelum seluruh persyaratan tersebut dipenuhi.
