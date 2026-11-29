# Catatan Peninjauan SOP dan Form PTP

> Dokumen kerja; bukan SOP, bukan persetujuan teknis, dan bukan pengesahan operasional. Catatan ini mencatat peninjauan struktural yang menjadi dasar perubahan label status pada naskah SOP, template Bab 7.3, dan tujuh checklist khusus Mesin Perkakas dan Produksi.

## 1. Dasar peninjauan

- Tanggal: 28 November 2026.
- Basis: `main` `23a5f7969d4d800bb5210c14367f22e841c6edb1` sebelum perubahan label ini.
- Objek: lima naskah di `../sop/`, sembilan template di `../forms/`, dan tujuh checklist khusus `FORM-PTP-MP-01`–`FORM-PTP-MP-07` (pembaruan berikutnya).
- Metode: pemeriksaan struktur, hierarki, tautan, kesesuaian Bab 7.3, dan konsistensi pernyataan status.
- Bukan bagian peninjauan: verifikasi visual PDF 139 halaman, legal opinion, SME review, validasi lapangan, penetapan nomor/revisi/tanggal berlaku, dan approval formal.

## 2. Hasil peninjauan

| Aspek | Hasil |
|---|---|
| Hierarki SOP | [SOP Payung](../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md) menjadi kerangka umum; empat SOP khusus menyatakan diri sebagai turunan dan memuat tautan relatif ke payung. |
| Bab 7.3 | Kesembilan butir masing-masing memiliki satu template; tautan SOP ke template dan indeks README aktif. [Audit penerapan Bab 7.3](AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md) menemukan kewajiban perencanaan diatur di empat SOP khusus; artefak khusus per kelompok saat audit belum tersedia dan template induk tidak dihitung sebagai dokumen khusus. |
| Checklist mesin perkakas | Tujuh checklist khusus MP-01–MP-07 kini tersedia untuk halaman 16–43 sumber; cakupan rekonstruksi lengkap menurut [catatan implementasi Tahap 2](WORK-IMPLEMENTASI-CHECKLIST-MESIN-PERKAKAS-TAHAP-2.md), tetapi discrepancy `MP-*` masih terbuka. |
| Checklist transmisi | Tiga checklist TM-01–TM-03 tersedia untuk halaman 62–64 sumber menurut [catatan implementasi Tahap 3](WORK-IMPLEMENTASI-CHECKLIST-TRANSMISI-TAHAP-3.md); 15 discrepancy `TM-B6-*` masih terbuka. |
| Checklist tanur | Empat checklist TN-01–TN-04 tersedia untuk halaman 83–99 sumber menurut [catatan implementasi Tahap 4](WORK-IMPLEMENTASI-CHECKLIST-TANUR-TAHAP-4.md); gate visual PDF, SME/OEM, lapangan, dan approval masih terbuka, serta kiln/oven tidak otomatis tercakup. |
| Checklist penggerak mula | Lima checklist PM-01–PM-05 tersedia untuk halaman 117–136 sumber menurut [catatan implementasi Tahap 5](WORK-IMPLEMENTASI-CHECKLIST-PENGGERAK-MULA-TAHAP-5.md); OCR/tabel perlu verifikasi visual dan generator/pressure system bukan otomatis termasuk. |
| Konsistensi isi | Tidak ditemukan penanda konflik, duplikasi H1, tautan rusak, atau nama file berspasi pada berkas yang diperiksa. |
| Identitas dokumen | Nomor dokumen, revisi terkendali, tanggal berlaku, pemilik, reviewer, approver, dan pejabat pengesah belum ditetapkan di naskah. |
| Discrepancy | `PTP-D001` sampai `PTP-D012` dalam [register discrepancy](REGISTER-DISCREPANCY-PTP.md) masih terbuka. |
| Gate penerbitan | Verifikasi PDF visual, legal review, SME review, validasi lapangan, dan approval formal masih tercatat pending pada [audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md). |

## 3. Keputusan peninjauan

Label status diubah menjadi:

- SOP: **TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU**.
- Form: **TEMPLATE TELAH DITINJAU — BELUM DISETUJUI**, dengan varian **TEMPLATE INDUK TELAH DITINJAU** dan **TEMPLATE KOORDINASI TELAH DITINJAU** sesuai jenisnya.
- Checklist khusus mesin perkakas: **TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL**.
- Checklist khusus transmisi tenaga mekanik: **TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL**.
- Checklist khusus tanur: **TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BOLEH DIGUNAKAN OPERASIONAL**.
- Checklist khusus penggerak mula: **TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BOLEH DIGUNAKAN OPERASIONAL**.

Perubahan ini hanya menyatakan bahwa peninjauan struktural telah dilakukan. Label baru **tidak** berarti dokumen disetujui, berlaku, terverifikasi terhadap PDF, lolos legal/SME, atau siap dipakai sebagai instruksi operasional. Gate pada Bab 15 SOP payung tetap berlaku penuh.

## 4. Dokumen yang label statusnya diselaraskan

- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`
- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`
- `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`
- `../sop/SOP-RIKSA-UJI-TANUR-FURNACE.md`
- `../sop/SOP-RIKSA-UJI-PENGGERAK-MULA.md`
- Sembilan berkas `FORM-PTP-01` sampai `FORM-PTP-09` di `../forms/`
- Tujuh berkas `FORM-PTP-MP-01` sampai `FORM-PTP-MP-07` di `../forms/`
- Tiga berkas `FORM-PTP-TM-01` sampai `FORM-PTP-TM-03` di `../forms/`
- Empat berkas `FORM-PTP-TN-01` sampai `FORM-PTP-TN-04` di `../forms/`
- Lima berkas `FORM-PTP-PM-01` sampai `FORM-PTP-PM-05` di `../forms/`
- `MARKDOWN/README.md`
- [Catatan cakupan Bab 7.3](CATATAN-CAKUPAN-DOKUMEN-PERENCANAAN-7-3.md)
- [Audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md)
- [RENCANA-REVISI-SUBSTANSIAL.md](../../_kerja/RENCANA-REVISI-SUBSTANSIAL.md)
- [AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md](AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md) — dokumen audit pendukung, berbasis snapshot `e846d53`.
- [WORK-IMPLEMENTASI-CHECKLIST-MESIN-PERKAKAS-TAHAP-2.md](WORK-IMPLEMENTASI-CHECKLIST-MESIN-PERKAKAS-TAHAP-2.md) — jejak rekonstruksi dan status tujuh checklist.
- [WORK-IMPLEMENTASI-CHECKLIST-TRANSMISI-TAHAP-3.md](WORK-IMPLEMENTASI-CHECKLIST-TRANSMISI-TAHAP-3.md) — jejak rekonstruksi dan status tiga checklist transmisi.
- [WORK-IMPLEMENTASI-CHECKLIST-TANUR-TAHAP-4.md](WORK-IMPLEMENTASI-CHECKLIST-TANUR-TAHAP-4.md) — jejak rekonstruksi dan status empat checklist tanur.
- [WORK-IMPLEMENTASI-CHECKLIST-PENGGERAK-MULA-TAHAP-5.md](WORK-IMPLEMENTASI-CHECKLIST-PENGGERAK-MULA-TAHAP-5.md) — jejak rekonstruksi dan status lima checklist penggerak mula.

## 5. Batasan dan tindak lanjut

1. Dokumen kerja historis di `docs/` masih menggunakan kata "draft" untuk menggambarkan tahap desk-review dan rekonstruksi. Status terkini mengikuti label pada naskah dan catatan ini, bukan kata "draft" dalam catatan historis tersebut.
2. Jangan menghapus frasa "belum disetujui dan belum berlaku" sebelum approval formal tersedia.
3. Selesaikan verifikasi PDF visual, penutupan `PTP-D001`–`PTP-D012`, legal review, SME review, validasi lapangan, document control, dan persetujuan formal.
4. Setelah gate dipenuhi, tetapkan nomor, revisi, tanggal berlaku, dan pejabat pengesah; baru ubah status menjadi berlaku melalui pengendalian dokumen CMJ.

## 6. Pembaruan setelah audit penerapan Bab 7.3

Audit penerapan Bab 7.3 masuk ke `main` melalui merge branch `audit/ptp-bab-7-3-empat-sop-khusus` dan memakai snapshot `e846d53`.

- Kewajiban perencanaan sudah diatur di empat SOP khusus, tetapi pada snapshot audit ITP, checklist, JSA, prosedur teknis, lembar pengukuran, dan rencana pengujian yang spesifik per tipe/konfigurasi peralatan belum tersedia sebagai artefak terpisah.
- Sembilan template induk di `../forms/` adalah kerangka awal; template tidak dihitung sebagai dokumen khusus peralatan yang siap direview dan disahkan.
- Temuan ini memperkuat batasan di bagian 3: perubahan label menjadi "telah ditinjau" tidak mengubah ketersediaan artefak, tidak menutup `PTP-D001`–`PTP-D012`, dan tidak mengesahkan SOP maupun form untuk pemakaian operasional.

## 7. Pembaruan setelah checklist khusus mesin perkakas

Branch `forms/ptp-checklist-mesin-perkakas-batch-2` di-merge ke `main`. Pembaruan yang dicatat:

- Tujuh checklist MP-01 bubut sampai MP-07 gergaji tersedia sebagai artefak terpisah untuk halaman 16–43 sumber; cakupan rekonstruksi lengkap, tetapi tidak berarti terverifikasi atau disetujui.
- Status ketujuh checklist diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL" sesuai keputusan bagian 3.
- SOP mesin perkakas §12.2, FORM-PTP-04, dan README ditautkan ke tujuh checklist; 22 path relatif pada berkas baru diperbaiki agar tautan dan path `.md` valid.
- Discrepancy `MP-01-D01`, `MP-02-D01`, `MP-03-D01`, `MP-03-D02`, `MP-04-D01`, `MP-05-D01`, `MP-06-D01`, `MP-06-D02`, `MP-07-D01`, `MP-07-D02`, `MP-ALL-D01`, dan `MP-ALL-D02` masih terbuka dan wajib ditutup sebelum penerbitan.
- Paket dokumen perencanaan belum lengkap secara keseluruhan: ITP, JSA, prosedur teknis, lembar pengukuran, dan rencana pengujian spesifik untuk kelompok/peralatan lain belum tersedia. Gate verifikasi PDF visual, review SME/legal, validasi lapangan, document control, dan approval formal tetap berlaku.

## 8. Pemeriksaan remote lanjutan

- `main` lokal dan remote berada pada `5d805f0ae6b1120abb0a4ef54ffa52d6709e684c`; tidak ada commit baru untuk di-merge.
- Branch `forms/ptp-checklist-transmisi-batch-3` menunjuk ke commit yang sama dengan `main`, tanpa commit unik (`0` commit). Branch ini dihapus setelah lolos `git merge-base --is-ancestor`; tidak ada perubahan isi yang perlu di-merge atau di-push.
- Status SOP, sembilan template, dan tujuh checklist tidak berubah dari keputusan bagian 3 dan 7: telah ditinjau, belum disetujui, belum berlaku.

## 9. Pembaruan checklist transmisi tenaga mekanik

Branch `forms/ptp-checklist-transmisi-batch-3` di-merge ke `main` dengan commit `e5b8405` sebagai dasar perubahan sebelum peninjauan.

- Tiga checklist TM-01 sabuk, TM-02 rantai, dan TM-03 roda gigi/gearbox tersedia sebagai artefak terpisah untuk halaman 62–64 sumber; JSA halaman 65–67 tetap rujukan dokumen kerja, bukan checklist operasional.
- Status ketiga checklist diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL" sesuai keputusan bagian 3; ini bukan validasi teknis maupun persetujuan.
- SOP transmisi §12, FORM-PTP-04, dan README ditautkan ke tiga checklist; path `.md` pada berkas baru diperbaiki dan duplikasi heading `G` pada FORM-PTP-04 dihilangkan dengan menomori ulang bagian pengesahan menjadi `H`.
- Discrepancy `TM-B6-01` sampai `TM-B6-15` masih terbuka, termasuk terminologi OCR, tabel listrik, kriteria Baik/Buruk, klasifikasi NDT, LOTO/zero-energy, dan sign-off.
- Paket dokumen perencanaan belum lengkap secara keseluruhan: ITP, JSA khusus, prosedur teknis, lembar pengukuran, dan rencana pengujian untuk kelompok/peralatan lain masih belum tersedia. Gate verifikasi PDF visual, review SME, validasi lapangan, document control, dan approval formal tetap berlaku.

## 10. Pembaruan checklist tanur

Branch `forms/ptp-checklist-tanur-batch-4` di-merge ke `main` dengan commit `d8e6253` sebagai dasar perubahan sebelum peninjauan.

- Empat checklist TN-01 blast furnace, TN-02 BOF, TN-03 EAF, dan TN-04 reheating furnace tersedia sebagai artefak terpisah berdasarkan cakupan transkripsi halaman 83–99.
- Status keempat checklist diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BOLEH DIGUNAKAN OPERASIONAL" sesuai keputusan bagian 3; ini bukan verifikasi teknis, legal, maupun persetujuan operasional.
- Cacat struktural diperbaiki: ekor duplikat berisi status dan bagian A/B yang diulang dibuang dari keempat form; bagian pengesahan FORM-PTP-04 dipindahkan ke akhir sebagai `I` agar urutan tetap berurutan.
- Kiln, oven, dan tipe tanur lain tidak otomatis tercakup; applicability dan kebutuhan checklist tambahan harus ditentukan per unit, scope, regulasi, desain/OEM, dan review SME.
- Gate masih terbuka: review visual PDF halaman 83–99, verifikasi SME/OEM atas metode/kriteria/safety prerequisites, validasi lapangan per tipe, serta approval dan document control.

## 11. Pembaruan checklist penggerak mula

Branch `forms/ptp-checklist-penggerak-mula-batch-5` di-merge ke `main` dengan commit `524090d` sebagai dasar perubahan sebelum peninjauan.

- Lima checklist PM-01 motor bakar, PM-02 turbin uap, PM-03 turbin gas, PM-04 turbin air, dan PM-05 turbin angin tersedia sebagai artefak terpisah berdasarkan transkripsi halaman 117–136.
- Status kelima checklist diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BOLEH DIGUNAKAN OPERASIONAL" sesuai keputusan bagian 3; ini bukan verifikasi teknis, legal, maupun persetujuan operasional.
- SOP penggerak mula §12, FORM-PTP-04, dan README ditautkan ke lima checklist. Bagian pengesahan FORM-PTP-04 tetap di akhir sebagai `J` setelah penambahan bagian `I`.
- Generator, pressure systems, dan sistem di luar scope tidak otomatis tercakup; antarmuka harus ditentukan per unit dan disetujui.
- Gate masih terbuka: verifikasi visual PDF halaman 117–136 (OCR, tabel, satuan, terminologi), review SME/OEM per jenis, review antarmuka listrik/pressure, legal/teknis, validasi lapangan, dan approval document control.

## 12. Daftar gate pengesahan

Tujuh gate yang masih kurang sebelum status dapat diubah menjadi berlaku dicatat terpisah di [GATE-PENGESAHAN-PTP.md](GATE-PENGESAHAN-PTP.md): verifikasi sumber visual, legal review, SME review, dokumen pendukung, validasi lapangan, document control, dan approval formal. Seluruh gate berstatus belum terpenuhi pada `3dae23e`; peninjauan struktural dan label "telah ditinjau" tidak menggantikan gate tersebut.

## 13. Pemeriksaan remote: SOP dan checklist listrik/penyalur petir

- Branch `docs/sop-instalasi-listrik-penyalur-petir` dan `docs/rekonstruksi-checklist-listrik-penyalur-petir` memiliki commit unik dan di-merge ke `main`. Branch `forms/ptp-checklist-signature-doc-0098` identik dengan `main` pada `c33ac6a`, sehingga dihapus tanpa merge.
- Naskah SOP gabungan instalasi listrik dan penyalur petir dipindahkan dari folder `SOP/` yang diabaikan git ke `../../instalasi-listrik-dan-penyalur-petir/sop/SOP-INSTALASI-LISTRIK-DAN-PENYALUR-PETIR.md`. Perapian tidak mengubah isi naskah.
- SOP dan lima dokumen kerja listrik/penyalur petir tetap berstatus draf rekonstruksi, belum ditinjau dan belum disahkan. Identitas `04.SOP-CMJ.I.2020`, 21 Juni 2021, revisi 00 serta pilihan satu SOP gabungan harus dikonfirmasi document control.
- Gate listrik/penyalur petir terpisah dari tujuh gate PTP di atas: verifikasi naskah resmi Permenaker 12/2015 jo. 33/2015, PER.02/MEN/1989 jo. 31/2015, edisi PUIL/SNI/IEC, review teknis per paket, validasi lapangan, document control, dan approval formal.
- Tidak ada label status PTP yang diubah oleh merge ini; kelima SOP, sembilan template, dan 19 checklist PTP tetap "telah ditinjau, belum disetujui dan belum berlaku".

## 14. Pembaruan matriks keterlacakan Paket B

Branch `docs/matriks-penyalur-petir-paket-b` di-merge ke `main` dengan commit `177bbd9` sebagai dasar perubahan sebelum peninjauan.

- [Matriks keterlacakan checklist penyalur petir](../../instalasi-listrik-dan-penyalur-petir/WORK-MATRIKS-KETERLACAKAN-CHECKLIST-PENYALUR-PETIR.md) memetakan ID B1–B11 ke basis verifikasi, bukti minimum, dan catatan pengendalian.
- Draf checklist Paket B dan catatan rekonstruksi kini saling terhubung dengan matriks tersebut; status item "Rekonstruksi checklist penyalur petir (paket B)" ditandai selesai sebagai kerangka, bukan sebagai kriteria teknis final.
- Matriks tidak menetapkan nilai pembumian, jarak pemisahan, jumlah terminasi udara, interval inspeksi, atau kriteria kontinuitas. Klausul PER.02/MEN/1989 jo. Permenaker 31/2015, PUIL/SNI, dan IEC 62305 masih harus diverifikasi dari sumber resmi.
- Status tetap draf kerja, belum ditinjau dan belum disahkan; dokumen ini bukan formulir operasional dan tidak mengubah status SOP maupun form PTP.

## 15. Audit konsistensi checklist listrik/penyalur petir

Branch `docs/audit-konsistensi-checklist-listrik-petir` di-merge ke `main` dengan commit `47a4c7f` sebagai dasar perubahan sebelum peninjauan.

- [WORK-AUDIT-KONSISTENSI-CHECKLIST.md](../../instalasi-listrik-dan-penyalur-petir/WORK-AUDIT-KONSISTENSI-CHECKLIST.md) mencatat tujuh temuan struktural/editorial (AUD-01–AUD-07) atas paket A dan B.
- Perbaikan langsung: cakupan matriks Paket B diselaraskan menjadi B1–B11 termasuk rekaman, frasa "Jenis/configuration" diperbaiki, dan struktur Paket A ditambah A10 — Rekaman pemeriksaan.
- Duplikasi bagian "Audit konsistensi" pada catatan rekonstruksi disatukan menjadi satu bagian 14.
- Audit bersifat struktural/editorial. Klausul PUIL/SNI/IEC dan acceptance criteria teknis masih pending, sehingga status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 16. Verifikasi regulasi listrik/penyalur petir

Branch `docs/verifikasi-regulasi-listrik-petir` di-merge ke `main` dengan commit `f69795e` sebagai dasar perubahan sebelum peninjauan.

- [WORK-VERIFIKASI-AWAL-REGULASI-2026.md](../../instalasi-listrik-dan-penyalur-petir/WORK-VERIFIKASI-AWAL-REGULASI-2026.md) mencatat pencabutan sebagian Permenaker 12/2015 oleh Permenaker 11/2026 pada Pasal 1 angka 13 dan Pasal 10 ayat (1), serta perubahan PER.02/MEN/1989 oleh Permenaker 31/2015 (Pasal 49A dan 49B).
- [WORK-PEMETAAN-PASAL-PER02-1989.md](../../instalasi-listrik-dan-penyalur-petir/WORK-PEMETAAN-PASAL-PER02-1989.md) memetakan Pasal 50–54 ke kelompok checklist B; nilai 5 ohm pada Pasal 54 ayat (1) dicatat sebagai teks peraturan yang **belum** boleh dipakai sebelum applicability, metode, dan status konsolidasi dikonfirmasi.
- Verifikasi referensi listrik lama diperbarui agar tidak menyatakan Permenaker 12/2015 jo. 33/2015 sebagai kerangka yang belum terpengaruh aturan 2026.
- Ini baru verifikasi awal atas metadata dan materi pokok sumber resmi, bukan audit pasal lengkap. Klausul, edisi, konsolidasi, review ahli, dan acceptance criteria masih pending; status dokumen tetap draf kerja, belum ditinjau dan belum disahkan.

## 17. Pemetaan teknis per ID Paket B

Branch `docs/detail-pemetaan-paket-b-ipp` di-merge ke `main` dengan commit `7fdc081` sebagai dasar perubahan sebelum peninjauan.

- [WORK-PEMETAAN-TEKNIS-PER-ID-PAKET-B.md](../../instalasi-listrik-dan-penyalur-petir/WORK-PEMETAAN-TEKNIS-PER-ID-PAKET-B.md) merinci objek, bukti lapangan/dokumen, dan pertanyaan verifikasi untuk kelompok ID B1–B11.
- Pemetaan ini menerjemahkan checklist ke kebutuhan verifikasi teknis, bukan menetapkan kriteria lulus/gagal, klausul spesifik, atau acceptance criteria. Nomor klausul PER.02/MEN/1989 yang sudah dipetakan tetap merujuk ke dokumen verifikasi pasal sebelumnya.
- Nilai 5 ohm tetap tidak otomatis dipakai; applicability, metode, konfigurasi, dan status konsolidasi harus dikonfirmasi lebih dulu.
- Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 18. Pemetaan klausul teknis Paket B

Branch `docs/klausul-teknis-paket-b-ipp` di-merge ke `main` dengan commit `8a0b0d9` sebagai dasar perubahan sebelum peninjauan.

- [WORK-PEMETAAN-KLAUSUL-TEKNIS-PAKET-B.md](../../instalasi-listrik-dan-penyalur-petir/WORK-PEMETAAN-KLAUSUL-TEKNIS-PAKET-B.md) memetakan pasal 1–54 PER.02/MEN/1989 dari PDF resmi JDIH ke kelompok ID B3–B11.
- Klausul kandidat diberi status "teridentifikasi", "parsial", atau "perlu review"; angka, dimensi, jarak, dan material historis tidak otomatis menjadi kriteria penerimaan. Ketentuan Pasal 50–54 wajib dikonsolidasikan dengan Permenaker 31/2015 dan perubahan berikutnya.
- Penomoran diselaraskan dengan checklist: B7 dan B8 hanya sampai 06, B11 adalah kelompok rekaman tanpa sub-ID bernomor. Baris "aspek lintas item" tidak menambah ID baru.
- Ini bukan pengesahan kriteria operasional maupun audit klausul final. Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 19. Konsolidasi regulasi dan standar teknis IPP

Branch `docs/konsolidasi-regulasi-standar-ipp` di-merge ke `main` dengan commit `d1db721` sebagai dasar perubahan sebelum peninjauan.

- [WORK-KONSOLIDASI-REGULASI-STANDAR-IPP.md](../../instalasi-listrik-dan-penyalur-petir/WORK-KONSOLIDASI-REGULASI-STANDAR-IPP.md) menyatukan status PER.02/MEN/1989, Permenaker 31/2015, 11/2026, 15/2026, UU 1/1970, serta IEC 62305 dan IEC 62561.
- Dokumen menetapkan hierarki sumber untuk checklist dan register gap prioritas tinggi: naskah konsolidasi, status Pasal 50–54, adopsi SNI atas IEC 62305, klausul IEC 62305-2/3/4, metode dan acceptance criteria, serta data desain lapangan.
- Keputusan sementara menolak penggunaan otomatis 5 ohm, interval 2 tahun, metode cakupan, separation distance, dan angka material historis sebagai kriteria lulus/gagal tanpa sumber terverifikasi.
- Ini bukan legal opinion, penetapan standar wajib, atau acceptance criteria. Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 20. Penyempurnaan checklist Paket B tahap 10

Dua branch di-merge ke `main`: `docs/penyempurnaan-checklist-paket-b` (commit `d12798e`) dan `docs/refine-checklist-paket-b-ipp` (commit `2015af8`, dengan `3146b2a`).

- [WORK-DRAF-CHECKLIST-PENYALUR-PETIR.md](../../instalasi-listrik-dan-penyalur-petir/WORK-DRAF-CHECKLIST-PENYALUR-PETIR.md) kini memisahkan jenis verifikasi dengan kode V (visual), D (dokumen/desain), M (pengukuran), F (uji fungsi), E (evaluasi teknis), dan R (rekaman).
- Kedua branch menambahkan panduan yang tumpang tindih; disatukan menjadi satu "Panduan klasifikasi pemeriksaan" dan satu "Aturan penilaian" agar tidak ada dua skema status yang bertentangan. Header tabel item diseragamkan, dan skema status ditandai sebagai usulan untuk review, belum disahkan CMJ.
- Struktur ID B1–B11 dipertahankan. Nilai 5 ohm, interval 2 tahun, metode cakupan, separation distance, ukuran/material, dan kriteria SPD tidak ditetapkan; item pengukuran/evaluasi memerlukan sumber dan kriteria sebelum keputusan.
- Ini penyempurnaan struktural tahap 10/13, bukan penetapan kriteria operasional. Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 21. Validasi metode ukur dan kriteria penerimaan IPP

Branch `validation/metode-ukur-kriteria-ipp` di-merge ke `main` dengan commit `c5c3c4a` sebagai dasar perubahan sebelum peninjauan.

- [WORK-VALIDASI-METODE-UKUR-KRITERIA-PENERIMAAN-IPP.md](../../instalasi-listrik-dan-penyalur-petir/WORK-VALIDASI-METODE-UKUR-KRITERIA-PENERIMAAN-IPP.md) memuat sembilan gerbang validasi (G1–G9) sebelum pengukuran, tinjauan metode B9 (kontinuitas, pembumian, bonding, SPD, pasca-sambaran), dan register kriteria yang seluruhnya masih **pending**.
- Tidak ada angka universal yang disahkan: nilai 5 ohm, interval pemeriksaan, batas kontinuitas, tegangan uji, jarak, dan kriteria SPD tidak dipindahkan menjadi pass/fail tanpa applicability, konsolidasi, standar, desain, dan metode terverifikasi.
- Metode pembumian tidak bersifat universal; fall-of-potential dan clamp-on masing-masing memiliki syarat konfigurasi dan batas. Jika gerbang kritis belum terpenuhi, hasil dicatat sebagai *belum dapat dinilai / basis pending*.
- Tahap 11/13 belum selesai sampai sumber clause-level, kriteria applicable, dan metode spesifik ditelaah serta disetujui reviewer teknis dan diuji pada konfigurasi nyata. Ini bukan SOP atau prosedur ukur lapangan. Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.

## 22. Pemisahan dokumen kerja dan operasional IPP

Branch `docs/finalisasi-dokumen-kerja-paket-b` di-merge ke `main` (commit `a2dc671`, `95603ca`; merge `1586aab`).

- [WORK-PEMISAHAN-DOKUMEN-KERJA-DAN-OPERASIONAL-IPP.md](../../instalasi-listrik-dan-penyalur-petir/WORK-PEMISAHAN-DOKUMEN-KERJA-DAN-OPERASIONAL-IPP.md) memisahkan artefak rekonstruksi/analisis (WORK) dari calon dokumen operasional dan inventarisnya. Catatan review ini tetap berada di kelompok dokumen kerja PTP.
- [WORK-DRAF-CHECKLIST-PENYALUR-PETIR.md](../../instalasi-listrik-dan-penyalur-petir/WORK-DRAF-CHECKLIST-PENYALUR-PETIR.md) diberi batas penggunaan Tahap 12/13: bukan checklist operasional terkendali sebelum review teknis, validasi metode/kriteria, persetujuan, kode/revisi, dan distribusi.
- Delapan kelompok calon dokumen operasional beserta syarat penerbitannya dicatat, termasuk SOP pemeriksaan IPP, checklist operasional, lembar metode, form data ukur, form temuan, form verifikasi tindak lanjut, template laporan, dan JSA/izin.
- Belum ada dokumen operasional yang diterbitkan atau diberi status berlaku. Status PTP tidak berubah.

## 23. Review teknis akhir dan gate penerbitan Paket B

Branch `review/teknis-akhir-paket-b` di-merge ke `main` dengan commit `5229f70` sebagai dasar perubahan sebelum peninjauan.

- [WORK-REVIEW-TEKNIS-AKHIR-PAKET-B.md](../../instalasi-listrik-dan-penyalur-petir/WORK-REVIEW-TEKNIS-AKHIR-PAKET-B.md) menyimpulkan **belum dapat diterbitkan** sebagai dokumen operasional terkendali; review bersifat dokumenter atas artefak repo, bukan inspeksi lapangan.
- Hold codes TH-01–TH-09, RH-01–RH-03, dan DC-01–DC-03 merangkum alasan: basis regulasi/standar belum terverifikasi, kriteria dan metode belum disahkan, uji coba belum dibuktikan, review ahli/approval belum ada, serta identitas dan pengendalian dokumen belum lengkap.
- Syarat penerbitan mencakup basis dan ruang lingkup, metode dan kriteria, keselamatan dan kompetensi, bukti/rekaman dan uji coba, serta review/approval/rilis; N/A wajib beralasan dan disetujui.
- Ini Tahap 13/13: dokumen review kerja, bukan persetujuan teknis atau bukti penerbitan. Status tetap draf kerja, belum ditinjau dan belum disahkan; status PTP tidak berubah.
