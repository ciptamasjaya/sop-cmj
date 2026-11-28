# Gate Pengesahan Dokumen PTP

> Dokumen kerja; bukan SOP, bukan persetujuan teknis, dan bukan pengesahan operasional. Dokumen ini melacak bukti yang masih kurang sebelum status dokumen diubah menjadi berlaku. Status terkini tetap "TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU" untuk SOP dan "TELAH DITINJAU — BELUM DISETUJUI" untuk form.

## 1. Acuan dan ruang lingkup

- Tanggal pencatatan: 29 November 2026.
- Basis: `main` `3dae23e9941d205e220aa0e56c50dc66febd296f`.
- Gate diambil dari Bab 15 [SOP Payung PTP](../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md) dan bagian 7 [Audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md).
- Objek: lima SOP, sembilan template Bab 7.3, dan 19 checklist khusus hasil lima batch rekonstruksi.
- [Catatan peninjauan](CATATAN-PENINJAUAN-SOP-DAN-FORM-PTP.md) mencatat perubahan label menjadi "telah ditinjau"; dokumen ini mencatat apa yang belum terbukti.

## 2. Ringkasan gate

| No. | Gate | Status | Bukti yang belum ada |
|---:|---|---|---|
| 1 | Verifikasi sumber visual | Belum | Pemeriksaan PDF asli terhadap transkripsi 139 halaman dan 39 discrepancy khusus belum selesai. |
| 2 | Legal review | Belum | Tidak ada hasil tinjauan regulasi, kewenangan, interval, tata cara, dan personel. |
| 3 | SME review | Belum | Tidak ada review teknis bertanda tangan per kelompok dan per jenis peralatan. |
| 4 | Dokumen pendukung | Belum | ITP, JSA spesifik, prosedur NDT, prosedur uji fungsi/beban, lembar pengukuran, dan rencana pengujian belum menjadi paket terkendali. |
| 5 | Validasi lapangan | Belum | Belum ada bukti uji keterpakaian, keselamatan, akses, alat, dan kriteria penghentian. |
| 6 | Document control | Belum | Nomor, revisi, tanggal berlaku, pemilik, reviewer, approver, distribusi, dan retensi belum ditetapkan. |
| 7 | Approval formal | Belum | Tidak ada penetapan atau tanda tangan pejabat pengesah. |

Jumlah discrepancy khusus: 12 `PTP-D` + 12 `MP-*` + 15 `TM-B6-*` = 39 item. Gate tanur dan penggerak mula juga memuat pemeriksaan visual tersendiri tanpa ID discrepancy permanen.

## 3. Rincian per gate

### Gate 1. Verifikasi sumber visual

- [Register discrepancy](REGISTER-DISCREPANCY-PTP.md) memuat 12 item: 5 `Terbuka`, 6 `Belum terverifikasi PDF`, dan 1 berstatus "Kerangka ditetapkan; mapping belum". Masalah meliputi identitas halaman 3–15, batas segmen, ITP, kriteria uji, NDT, tabel, dan pemetaan ke empat kelompok PTP.
- [Catatan implementasi Tahap 2](WORK-IMPLEMENTASI-CHECKLIST-MESIN-PERKAKAS-TAHAP-2.md) memuat 12 discrepancy `MP-*`, antara lain duplikasi OCR, judul spesifikasi yang salah, unit/nomenklatur, penomoran subitem, dan tabel listrik yang tidak mempertahankan susunan kolom.
- [Catatan implementasi Tahap 3](WORK-IMPLEMENTASI-CHECKLIST-TRANSMISI-TAHAP-3.md) memuat 15 discrepancy `TM-B6-01` sampai `TM-B6-15`, termasuk terminologi OCR, tabel listrik, pilihan Baik/Buruk tanpa kriteria, klasifikasi NDT, LOTO/zero-energy, dan sign-off.
- [Catatan implementasi Tahap 4](WORK-IMPLEMENTASI-CHECKLIST-TANUR-TAHAP-4.md) masih membuka review visual PDF halaman 83–99 untuk layout, label, item, dan tabel yang terfragmentasi.
- [Catatan implementasi Tahap 5](WORK-IMPLEMENTASI-CHECKLIST-PENGGERAK-MULA-TAHAP-5.md) masih membuka verifikasi visual halaman 117–136 untuk tabel, satuan, terminologi, dan alignment OCR.
- Bukti penutup: catatan verifikasi per halaman atau per item yang menyebut nomor halaman, temuan, koreksi, dan penanda tangan verifikator.

### Gate 2. Legal review

- Naskah SOP mengacu Permenaker 38/2016. [Catatan penyusunan SOP tanur](WORK-PENYUSUNAN-SOP-TANUR-FURNACE.md) dan [SOP penggerak mula](WORK-PENYUSUNAN-SOP-PENGGERAK-MULA.md) mencatat pencabutan sebagian oleh Permenaker 11/2026 dan perubahan oleh Permenaker 15/2026; status konsolidasinya masih perlu diperiksa. Referensi `SNI 7395:2014` tidak ditemukan di naskah Markdown repositori dan perlu dikonfirmasi bila hendak dijadikan dasar.
- Yang perlu diperiksa: kewenangan regulator, status regulasi dan pencabutan sebagian, interval riksa uji, tata cara pengujian, serta persyaratan kompetensi personel.
- Bukti penutup: catatan legal review tertanggal yang menyebut pasal/regulasi, kesimpulan applicability, dan reviewer yang kompeten.

### Gate 3. SME review

- Mesin perkakas dan produksi: validasi metode, parameter, dan keselamatan khusus mesin gerinda.
- Transmisi tenaga mekanik: review mekanik dan listrik, termasuk LOTO dan energi tersimpan.
- Tanur: review burner/BMS, gas train, cooling, refractory, interlock, dan test plan per tipe.
- Penggerak mula: review per jenis mesin, overspeed/trip, sistem bahan bakar, steam, waterway, dan antarmuka generator/pressure system.
- Bukti penutup: lembar review SME per kelompok berisi metode, batas, acceptance criteria, applicability, antarmuka teknis, nama reviewer, kompetensi, dan tanggal.

### Gate 4. Dokumen pendukung

- Sembilan template di `../forms/` dan [catatan cakupan Bab 7.3](CATATAN-CAKUPAN-DOKUMEN-PERENCANAAN-7-3.md) baru menyediakan kerangka. [Audit penerapan Bab 7.3](AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md) menyatakan artefak spesifik per kelompok belum tersedia pada snapshot audit.
- Yang belum ada sebagai dokumen terkendali: ITP per unit, JSA spesifik per tipe/lokasi/task, prosedur NDT, prosedur uji fungsi dan beban, lembar pengukuran, serta rencana pengujian.
- Checklist tidak menetapkan acceptance criteria, toleransi, setpoint, interval, atau beban uji. Nilai tersebut harus ditelusurkan ke regulasi, desain/OEM, standar, dan prosedur yang disetujui.
- Bukti penutup: inventaris artefak dengan ID, revisi, cakupan, status review, dan hubungan ke SOP/ITP.

### Gate 5. Validasi lapangan

- Yang diuji: keterpakaian formulir, akses dan kondisi aman, ketersediaan alat dan kalibrasi, isolasi energi, koordinasi operator, komunikasi, kriteria stop/abort, dan alur pelaporan temuan.
- Bukti penutup: laporan uji coba lapangan per tipe peralatan beserta tanggal, lokasi, peserta, temuan, dan tindak lanjut yang ditutup.

### Gate 6. Document control

- [Audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md) bagian 7 meminta penetapan nomor, pemilik, revisi, tanggal berlaku, reviewer, approver, distribusi, retensi, dan mekanisme perubahan.
- Hingga kini naskah tidak memuat nomor dokumen, revisi terkendali, tanggal berlaku, atau pejabat pengesah.
- Bukti penutup: register dokumen terkendali CMJ yang mencantumkan seluruh field tersebut untuk lima SOP, sembilan template, dan 19 checklist yang akan dipakai.

### Gate 7. Approval formal

- Bab 15 SOP payung melarang penggunaan naskah sebagai prosedur operasional sebelum seluruh gate dipenuhi dan persetujuan formal diberikan.
- Merge commit, indeks README, dan label "telah ditinjau" bukan persetujuan.
- Bukti penutup: penetapan status berlaku oleh pejabat berwenang melalui document control, dengan tanggal berlaku dan tanda tangan.

## 4. Urutan penutupan

1. Tutup 39 discrepancy dan verifikasi visual PDF, catat koreksinya.
2. Selesaikan legal review dan SME review per kelompok.
3. Susun serta setujui paket dokumen pendukung yang belum tersedia.
4. Lakukan validasi lapangan dan uji keterpakaian formulir.
5. Tetapkan identitas dokumen melalui document control.
6. Lakukan approval formal.
7. Baru setelah itu ubah label status dan sebut tanggal berlaku di naskah.

## 5. Aturan pembaruan dokumen ini

- Tandai gate selesai hanya bila buktinya dapat ditunjukkan di repositori atau melalui register dokumen CMJ.
- Jangan menghapus frasa "belum disetujui dan belum berlaku" sebelum gate 7 selesai.
- Jika gate selesai sebagian, perbarui kolom "Bukti yang belum ada" dan sertakan tautan bukti, bukan mengubah status keseluruhan.
- Perubahan status akhir tetap mengikuti pengendalian dokumen CMJ dan dicatat di [catatan peninjauan](CATATAN-PENINJAUAN-SOP-DAN-FORM-PTP.md) serta [README](../../README.md).
