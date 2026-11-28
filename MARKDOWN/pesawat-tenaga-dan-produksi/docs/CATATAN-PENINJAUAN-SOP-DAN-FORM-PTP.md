# Catatan Peninjauan SOP dan Form PTP

> Dokumen kerja; bukan SOP, bukan persetujuan teknis, dan bukan pengesahan operasional. Catatan ini mencatat peninjauan struktural yang menjadi dasar perubahan label status pada naskah SOP dan template Bab 7.3.

## 1. Dasar peninjauan

- Tanggal: 28 November 2026.
- Basis: `main` `23a5f7969d4d800bb5210c14367f22e841c6edb1` sebelum perubahan label ini.
- Objek: lima naskah di `../sop/` dan sembilan template di `../forms/`.
- Metode: pemeriksaan struktur, hierarki, tautan, kesesuaian Bab 7.3, dan konsistensi pernyataan status.
- Bukan bagian peninjauan: verifikasi visual PDF 139 halaman, legal opinion, SME review, validasi lapangan, penetapan nomor/revisi/tanggal berlaku, dan approval formal.

## 2. Hasil peninjauan

| Aspek | Hasil |
|---|---|
| Hierarki SOP | [SOP Payung](../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md) menjadi kerangka umum; empat SOP khusus menyatakan diri sebagai turunan dan memuat tautan relatif ke payung. |
| Bab 7.3 | Kesembilan butir masing-masing memiliki satu template; tautan SOP ke template dan indeks README aktif. [Audit penerapan Bab 7.3](AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md) menemukan kewajiban perencanaan diatur di empat SOP khusus, tetapi artefak khusus per kelompok belum tersedia; template induk tidak dihitung sebagai dokumen khusus. |
| Konsistensi isi | Tidak ditemukan penanda konflik, duplikasi H1, tautan rusak, atau nama file berspasi pada berkas yang diperiksa. |
| Identitas dokumen | Nomor dokumen, revisi terkendali, tanggal berlaku, pemilik, reviewer, approver, dan pejabat pengesah belum ditetapkan di naskah. |
| Discrepancy | `PTP-D001` sampai `PTP-D012` dalam [register discrepancy](REGISTER-DISCREPANCY-PTP.md) masih terbuka. |
| Gate penerbitan | Verifikasi PDF visual, legal review, SME review, validasi lapangan, dan approval formal masih tercatat pending pada [audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md). |

## 3. Keputusan peninjauan

Label status diubah menjadi:

- SOP: **TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU**.
- Form: **TEMPLATE TELAH DITINJAU — BELUM DISETUJUI**, dengan varian **TEMPLATE INDUK TELAH DITINJAU** dan **TEMPLATE KOORDINASI TELAH DITINJAU** sesuai jenisnya.

Perubahan ini hanya menyatakan bahwa peninjauan struktural telah dilakukan. Label baru **tidak** berarti dokumen disetujui, berlaku, terverifikasi terhadap PDF, lolos legal/SME, atau siap dipakai sebagai instruksi operasional. Gate pada Bab 15 SOP payung tetap berlaku penuh.

## 4. Dokumen yang label statusnya diselaraskan

- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`
- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`
- `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`
- `../sop/SOP-RIKSA-UJI-TANUR-FURNACE.md`
- `../sop/SOP-RIKSA-UJI-PENGGERAK-MULA.md`
- Sembilan berkas `FORM-PTP-01` sampai `FORM-PTP-09` di `../forms/`
- `MARKDOWN/README.md`
- [Catatan cakupan Bab 7.3](CATATAN-CAKUPAN-DOKUMEN-PERENCANAAN-7-3.md)
- [Audit integrasi Tahap 6](AUDIT-INTEGRASI-SOP-PTP-TAHAP-6.md)
- [RENCANA-REVISI-SUBSTANSIAL.md](../../_kerja/RENCANA-REVISI-SUBSTANSIAL.md)
- [AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md](AUDIT-PENERAPAN-BAB-7-3-EMPAT-SOP-KHUSUS.md) — dokumen audit pendukung, berbasis snapshot `e846d53`.

## 5. Batasan dan tindak lanjut

1. Dokumen kerja historis di `docs/` masih menggunakan kata "draft" untuk menggambarkan tahap desk-review dan rekonstruksi. Status terkini mengikuti label pada naskah dan catatan ini, bukan kata "draft" dalam catatan historis tersebut.
2. Jangan menghapus frasa "belum disetujui dan belum berlaku" sebelum approval formal tersedia.
3. Selesaikan verifikasi PDF visual, penutupan `PTP-D001`–`PTP-D012`, legal review, SME review, validasi lapangan, document control, dan persetujuan formal.
4. Setelah gate dipenuhi, tetapkan nomor, revisi, tanggal berlaku, dan pejabat pengesah; baru ubah status menjadi berlaku melalui pengendalian dokumen CMJ.

## 6. Pembaruan setelah audit penerapan Bab 7.3

Audit penerapan Bab 7.3 masuk ke `main` melalui merge branch `audit/ptp-bab-7-3-empat-sop-khusus` dan memakai snapshot `e846d53`.

- Kewajiban perencanaan sudah diatur di empat SOP khusus, tetapi ITP, checklist, JSA, prosedur teknis, lembar pengukuran, dan rencana pengujian yang spesifik per tipe/konfigurasi peralatan belum tersedia sebagai artefak terpisah.
- Sembilan template induk di `../forms/` adalah kerangka awal; template tidak dihitung sebagai dokumen khusus peralatan yang siap direview dan disahkan.
- Temuan ini memperkuat batasan di bagian 3: perubahan label menjadi "telah ditinjau" tidak mengubah ketersediaan artefak, tidak menutup `PTP-D001`–`PTP-D012`, dan tidak mengesahkan SOP maupun form untuk pemakaian operasional.
