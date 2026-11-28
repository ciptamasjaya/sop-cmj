# Catatan Cakupan Dokumen Perencanaan 7.3 — SOP Payung PTP

> Dokumen kerja; bukan SOP dan bukan persetujuan teknis. Catatan ini memeriksa [Bab 7.3 SOP Payung Riksa Uji PTP](../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md#73-dokumen-perencanaan) berdasarkan `main` `e846d53278c278f5f9849809d8b52d60a5dced10` pada 28 November 2026, setelah sembilan template Bab 7.3 masuk ke repositori.

## 1. Kesimpulan

Bab 7.3 **lengkap secara cakupan dan struktur**: kesembilan butir yang tercantum di dalamnya masing-masing memiliki satu template, `FORM-PTP-01` sampai `FORM-PTP-09`, di folder `../forms/`. Tautan dari Bab 7.3 ke kesembilan template aktif, dan README mengindeks kesembilan template tersebut.

Kesembilan template masih berstatus **telah ditinjau, belum disetujui**. Bab 7.3 menyatakan bahwa template belum berstatus dokumen terkendali/berlaku sampai nomor, revisi, pemilik, reviewer, approver, dan persetujuan formal ditetapkan; checklist teknis rinci, metode, acceptance criteria, frekuensi, parameter, dan batas ukur masih harus ditentukan per jenis serta konfigurasi unit. SOP payung dan keempat SOP khusus juga berstatus **TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU** menurut bagian 15.

**Kesimpulan: cakupan dan struktur Bab 7.3 sudah lengkap (9/9); paket dokumen perencanaan yang sah dan siap dipakai operasional belum tersedia.**

## 2. Rincian per butir

| No | Butir 7.3 | Template | Batas yang masih terbuka |
|---:|---|---|---|
| 1 | Rencana kerja dan daftar personel | [FORM-PTP-01](../forms/FORM-PTP-01-RENCANA-KERJA-DAN-PERSONEL.md) | Bukan penugasan personel atau izin lokasi; identitas dan pengesahan dokumen belum ditetapkan |
| 2 | ITP | [FORM-PTP-02](../forms/FORM-PTP-02-ITP.md) | Tidak menetapkan metode, frekuensi, nilai batas, atau acceptance criteria universal |
| 3 | JSA/risk assessment | [FORM-PTP-03](../forms/FORM-PTP-03-JSA-RISK-ASSESSMENT.md) | Wajib divalidasi lapangan; bukan pengganti izin kerja, HIRADC, atau prosedur darurat lokasi |
| 4 | Checklist/form pemeriksaan | [FORM-PTP-04](../forms/FORM-PTP-04-CHECKLIST-PEMERIKSAAN.md) | Kerangka induk; item teknis per tipe PTP dan validasi SME masih diperlukan |
| 5 | Prosedur/instruksi teknis khusus | [FORM-PTP-05](../forms/FORM-PTP-05-REGISTER-PROSEDUR-TEKNIS.md) | Register identifikasi metode, bukan isi prosedur teknis; review dan persetujuan metode belum final |
| 6 | Daftar alat ukur dan peralatan uji | [FORM-PTP-06](../forms/FORM-PTP-06-REGISTER-ALAT-UKUR-PERALATAN-UJI.md) | Persyaratan kalibrasi/verifikasi per alat, metode, dan sistem mutu belum ditetapkan |
| 7 | Rencana NDT atau pengujian khusus | [FORM-PTP-07](../forms/FORM-PTP-07-RENCANA-NDT-PENGUJIAN-KHUSUS.md) | Tidak memuat prosedur NDT atau acceptance criteria universal; prosedur tertulis dan personel berkualifikasi tetap diperlukan |
| 8 | Rencana isolasi energi/LOTO dan izin kerja | [FORM-PTP-08](../forms/FORM-PTP-08-RENCANA-ISOLASI-ENERGI-LOTO-IZIN-KERJA.md) | Tidak menggantikan LOTO, permit to work, atau otorisasi pemilik/pengelola lokasi |
| 9 | Pengamanan area, komunikasi, dan tanggap darurat | [FORM-PTP-09](../forms/FORM-PTP-09-RENCANA-PENGAMANAN-KOMUNIKASI-TANGGAP-DARURAT.md) | Harus diselaraskan dengan emergency response plan, aturan akses, dan sistem komunikasi lokasi |

Dokumen rekonstruksi ITP, JSA, checklist, dan prosedur per batch tetap berada di `docs/` sebagai catatan kerja. Template di `../forms/` adalah instrumen pelaksanaan, bukan catatan rekonstruksi; keduanya tidak saling menggantikan.

## 3. Batasan yang dinyatakan SOP

- **Bagian 7.3:** dokumen yang tidak applicable harus diberi status dan alasan, bukan dibiarkan kosong tanpa penjelasan. Template induk tidak dengan sendirinya menjadi checklist teknis yang siap digunakan.
- **Bagian 14 (baris 322–336):** daftar dokumen terkait menunjukkan hubungan antar dokumen, bukan pernyataan bahwa seluruh dokumen telah selesai, disahkan, atau wajib digunakan untuk setiap pekerjaan.
- **Bagian 15 (baris 338–347):** SOP hanya dapat diberlakukan setelah tinjauan legal dan teknis, pemeriksaan konsistensi dengan empat SOP khusus, konfirmasi peran serta document control CMJ, review SME, serta penetapan nomor, revisi, tanggal berlaku, dan persetujuan formal.
- Audit integrasi Tahap 6 memakai snapshot `891050b`, sebelum template masuk. Temuan `PTP-I06` masih berlaku: tersedianya struktur template tidak membuktikan paket dokumen pendukung telah disahkan.

## 4. Tindak lanjut

1. Isi dan sesuaikan template per pekerjaan; beri status dan alasan untuk dokumen yang tidak applicable.
2. Tetapkan isi teknis per unit: checklist rinci, metode dan kriteria penerimaan, frekuensi, parameter, batas ukur, NDT, izin kerja/LOTO, serta rencana darurat lokasi.
3. Tetapkan nomor, revisi, pemilik, reviewer, approver, dan pengendalian dokumen CMJ sebelum template dipakai secara operasional.
4. Pertahankan catatan rekonstruksi di `docs/`; jangan menjadikannya pengganti template resmi atau instruksi teknis.
5. Perbarui catatan ini setelah verifikasi visual PDF sumber, penutupan discrepancy, legal review, SME review, validasi lapangan, dan approval formal selesai.
