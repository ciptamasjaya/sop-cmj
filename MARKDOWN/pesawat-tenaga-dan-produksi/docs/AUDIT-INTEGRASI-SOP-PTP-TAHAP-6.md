# Audit Integrasi Dokumen PTP — Tahap 6

> **Dokumen kerja audit; bukan SOP dan bukan persetujuan teknis.** Audit ini memeriksa struktur repositori, pemisahan artefak, hubungan antar-SOP, indeks, dan konsistensi status berdasarkan isi Markdown pada branch `main` setelah merge PR #12. Audit ini bukan verifikasi visual PDF sumber, legal opinion, SME review, atau validasi lapangan.

> **Pembaruan (`e846d53`, 28 November 2026):** setelah snapshot audit diambil, Bab 7.3 SOP Payung dihubungkan ke sembilan template di folder `../forms/`. Temuan dan kesimpulan Tahap 6 tetap merupakan kondisi pada `891050b`; pembaruan ini hanya mencatat perubahan struktur dan status yang sudah dapat dibuktikan dari repositori.

> **Pembaruan status (28 November 2026):** kelima SOP dan sembilan template telah ditinjau secara struktural. Label terkini adalah "TELAH DITINJAU — BELUM DISETUJUI DAN BELUM BERLAKU" untuk SOP dan "TEMPLATE TELAH DITINJAU — BELUM DISETUJUI" untuk form. Peninjauan ini bukan persetujuan teknis, legal, atau operasional; temuan Tahap 6 tetap berlaku pada snapshot `891050b`.

## 1. Identitas audit

- Basis audit: `main` pada merge commit `891050b5e87190fbc4d28e599e2bf784a639d371`.
- PR terakhir yang masuk: PR #12 — SOP Riksa Uji Penggerak Mula.
- Cakupan: folder `source/`, `sop/`, `docs/`, indeks `MARKDOWN/README.md`, lima naskah SOP PTP, register discrepancy, peta rekonstruksi, dan dokumen audit/kerja utama.
- Tujuan: memastikan struktur dokumen hasil rekonstruksi tidak mencampur sumber, SOP, dan catatan kerja; memastikan relasi SOP payung dan SOP khusus dapat ditelusuri; mencatat gap yang masih menghalangi penerbitan.

## 2. Hasil pemeriksaan struktur

Struktur PTP pada repositori telah mengikuti pemisahan sumber, naskah SOP, catatan kerja, dan template pendukung:

| Folder | Fungsi | Hasil |
|---|---|---|
| `source/` | Transkripsi sumber asli | Ada `../source/SOP-BIDANG-PTP.md` sebagai sumber transkripsi 139 halaman |
| `sop/` | Naskah SOP hasil rekonstruksi | Ada 5 naskah: 1 SOP payung dan 4 SOP kelompok |
| `docs/` | Dokumen kerja, rekonstruksi, audit, inventaris, discrepancy dan validasi | Dokumen kerja PTP berada di sini; bukan bagian dari naskah SOP |
| `forms/` | Template pendukung Bab 7.3 SOP Payung (saat itu draft) | Sembilan template `FORM-PTP-01` sampai `FORM-PTP-09` tersedia; belum disetujui |

Lima naskah pada `sop/`:
1. `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`
2. `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`
3. `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`
4. `../sop/SOP-RIKSA-UJI-TANUR-FURNACE.md`
5. `../sop/SOP-RIKSA-UJI-PENGGERAK-MULA.md`

**Kesimpulan struktur:** pembagian folder sudah benar secara arsitektur. SOP khusus tidak ditempatkan di `docs/`; dokumen rekonstruksi/audit tidak dimasukkan ke `sop/`. ITP, checklist, JSA, prosedur NDT dan test record tetap diperlakukan sebagai artefak terpisah yang perlu dibuat/dikendalikan sesuai kebutuhan, bukan dianggap otomatis telah tersedia sebagai dokumen operasional.

Pada `e846d53`, artefak pendukung Bab 7.3 diberi folder tersendiri, `../forms/`, dan seluruh sembilan template ditautkan dari Bab 7.3 SOP Payung. Penempatan ini menjaga pemisahan antara naskah SOP, catatan kerja, dan instrumen pelaksanaan. Karena template saat itu masih draft, kesimpulan di atas tetap berlaku.

## 3. Integrasi SOP payung dan SOP khusus

### 3.1 Hierarki dan hubungan

- SOP Payung PTP menetapkan alur umum: penerimaan penugasan, penetapan scope, perencanaan, keselamatan, pemeriksaan/pengujian, evaluasi, pelaporan dan rekaman.
- Empat SOP khusus menyatakan diri sebagai turunan SOP Payung PTP.
- SOP khusus mengatur karakteristik kelompok masing-masing; ketentuan umum dan tanggung jawab lintas kelompok tetap mengacu pada SOP payung.
- Naskah khusus yang diperiksa menggunakan tautan relatif ke SOP payung dengan nama file yang sesuai.

### 3.2 Batas dan antarmuka

SOP khusus mengakui adanya antarmuka dengan bidang atau sistem lain, seperti instalasi listrik, bejana/pipa bertekanan, sistem hidrolik/pneumatik, generator, lifting equipment, gas buang dan lingkungan kerja. Pemeriksaan di luar scope atau kompetensi tidak boleh dianggap tercakup hanya karena komponen tersebut terpasang pada unit PTP.

### 3.3 Konsistensi prinsip evaluasi

Prinsip berikut konsisten pada kerangka payung dan naskah khusus:
- metode dipilih berdasarkan tipe, konfigurasi, kondisi, risiko, scope dan dasar teknis/regulasi;
- kriteria penerimaan harus dapat ditelusuri;
- interval, persentase beban, durasi, dan nilai batas tidak digeneralisasi dari OCR atau kebiasaan;
- kondisi tidak diperiksa/tidak dapat diakses/tidak applicable dibedakan dari kondisi lulus;
- NDT, pengujian dinamis dan uji beban memerlukan metode, personel, kriteria, pengendalian risiko dan persetujuan yang sesuai;
- kesimpulan dibatasi oleh bukti, metode, scope dan kewenangan.

**Catatan:** keseragaman prinsip tidak berarti rincian teknis setiap SOP telah divalidasi. Audit ini tidak menyatakan bahwa seluruh klausul teknis bebas konflik atau sudah sesuai untuk semua tipe peralatan.

## 4. Status dokumen dan pemisahan catatan kerja

Naskah SOP payung dan SOP khusus yang diperiksa menampilkan status draft/belum disetujui/belum berlaku. Naskah Penggerak Mula juga secara eksplisit memisahkan catatan rekonstruksi, discrepancy, dan validasi dari isi SOP.

Dokumen berikut tetap berada di `docs/`:
- dokumen penyusunan SOP payung;
- dokumen harmonisasi Mesin Perkakas dan Produksi;
- dokumen penyusunan Transmisi Tenaga Mekanik;
- dokumen penyusunan Tanur;
- dokumen penyusunan Penggerak Mula;
- peta rekonstruksi sumber PTP;
- register discrepancy;
- inventaris artefak dan form/checklist;
- audit struktur/identitas dan audit rekonstruksi;
- dokumen kerja rekonstruksi ITP, prosedur, checklist/form, dan JSA per batch.

Pemisahan ini harus dipertahankan. Jangan memindahkan progres, temuan audit, daftar tugas, keputusan editorial atau status batch ke badan SOP operasional.

## 5. Pemeriksaan register discrepancy

Register utama menggunakan ID berurutan dan konsisten `PTP-D001` sampai `PTP-D012`. Pada versi yang diperiksa tidak ditemukan pola campuran `PTP-D01` dan `PTP-D001` dalam register utama.

Item yang masih terbuka/menunggu verifikasi mencakup:
- ITP, frekuensi, coverage dan applicability;
- konflik identitas/header prosedur lintas kelompok;
- klasifikasi primer/sekunder dan basis keputusan;
- interval pemeriksaan/pengujian serta load test;
- prosedur dan parameter NDT;
- identitas/batas form, checklist dan JSA;
- fidelitas OCR, tabel, diagram, angka dan pagination;
- pemetaan empat kelompok PTP terhadap artefak sumber.

ID yang konsisten tidak berarti discrepancy telah ditutup. Status setiap item harus diperbarui hanya setelah bukti PDF visual, referensi hukum/teknis, dan/atau review SME yang relevan tersedia.

## 6. Temuan integrasi dan tindak lanjut

| ID audit | Temuan | Dampak | Tindak lanjut |
|---|---|---|---|
| PTP-I01 | Struktur `source/`, `sop/`, dan `docs/` telah terpisah dengan benar | Risiko tercampurnya dokumen terkendali dan catatan kerja berkurang | Pertahankan arsitektur folder dan aturan penempatan |
| PTP-I02 | Lima SOP PTP tersedia: payung dan empat kelompok | Cakupan struktur empat kelompok telah terwakili | Pertahankan relasi payung–khusus; lakukan review teknis per kelompok |
| PTP-I03 | README mengindeks lima SOP dan dokumen penyusunan utama, tetapi belum menjadi katalog lengkap seluruh dokumen kerja/rekonstruksi PTP | Pembaca belum memperoleh satu titik masuk untuk seluruh artefak kerja | Tambahkan tautan audit integrasi; bila diperlukan, buat katalog docs terpisah setelah inventaris final |
| PTP-I04 | Register discrepancy memiliki ID PTP-D001–PTP-D012 yang konsisten, tetapi item-item substantif masih terbuka | Risiko gap sumber/teknis dianggap selesai hanya karena SOP telah disusun | Pertahankan status terbuka sampai bukti verifikasi tersedia |
| PTP-I05 | Semua naskah berstatus draft dan belum berlaku pada snapshot audit | Tidak boleh digunakan sebagai prosedur operasional yang disahkan | Lengkapi legal review, SME review, validasi lapangan, approval dan document control |
| PTP-I06 | ITP, checklist, JSA, prosedur NDT dan test record disebut sebagai dokumen terkait/terpisah, tetapi audit ini tidak membuktikan bahwa paket terkendali untuk seluruh kelompok telah diterbitkan | Pelaksanaan belum dapat mengandalkan keberadaan artefak pendukung yang belum disahkan | Inventaris, susun, review, beri ID/revisi, dan setujui artefak berdasarkan scope layanan. Sembilan template Bab 7.3 di `../forms/` tersedia pasca-snapshot (label terkini: telah ditinjau), tetapi belum disahkan |
| PTP-I07 | Peta rekonstruksi menegaskan 139 halaman baru ditutup pada tahap desk review OCR; verifikasi PDF visual masih pending | Kesalahan tabel, angka, identitas, gambar atau batas halaman mungkin belum terdeteksi | Cocokkan seluruh 139 halaman PDF dengan transkripsi dan hasil rekonstruksi |

## 7. Gate sebelum penerbitan SOP

Tahap rekonstruksi dan integrasi repositori dapat ditutup, tetapi penerbitan operasional tetap ditahan sampai seluruh gate yang relevan dipenuhi:

1. **Verifikasi sumber:** periksa PDF asli secara visual, terutama sampul, ID, revisi, header/footer, tabel, diagram, angka, form dan JSA.
2. **Legal review:** periksa naskah regulasi, perubahan, pencabutan sebagian, kewenangan, interval, tata cara riksa uji dan persyaratan personel yang berlaku.
3. **SME review:** validasi metode, parameter, batas, acceptance criteria, applicability dan antarmuka teknis per kelompok/peralatan.
4. **Dokumen pendukung:** selesaikan ITP, checklist/form, JSA, prosedur NDT, prosedur uji fungsi/beban dan rekaman sesuai kebutuhan aktual.
5. **Validasi lapangan:** uji keterlaksanaan metode, keselamatan, akses, alat, komunikasi, stop criteria dan alur pelaporan.
6. **Document control:** tetapkan nomor, pemilik, revisi, tanggal berlaku, reviewer, approver, distribusi, retensi dan mekanisme perubahan.
7. **Persetujuan:** lakukan approval formal sebelum status dokumen diubah dari draft menjadi berlaku.

Tidak boleh menghapus peringatan draft hanya karena PR telah di-merge atau seluruh file telah tersedia di repositori.

## 8. Kesimpulan audit integrasi

**Struktur dan hierarki dokumen PTP telah terintegrasi pada tingkat repositori:** sumber berada di `source/`, lima naskah SOP berada di `sop/`, dan dokumen rekonstruksi/audit berada di `docs/`. SOP Payung menjadi kerangka umum bagi empat SOP khusus. Register discrepancy memiliki penomoran konsisten PTP-D001–PTP-D012.

Namun, **integrasi repositori bukan pengesahan teknis.** Verifikasi visual PDF 139 halaman, penutupan discrepancy, legal review, SME review, penyelesaian artefak pendukung, validasi lapangan dan approval formal masih merupakan pekerjaan terbuka. Pada snapshot audit, seluruh lima SOP berstatus DRAFT — BELUM DISETUJUI DAN BELUM BERLAKU; status itu belum diubah menjadi berlaku sampai gate tersebut dipenuhi. Hal yang sama berlaku untuk sembilan template Bab 7.3 yang ditambahkan setelah snapshot audit: struktur sudah lengkap, status draft dan gate persetujuan belum berubah.

---
Audit ini menutup Tahap 6/6 untuk integrasi struktur dan dokumen kerja PTP. Audit ini tidak menutup validasi teknis, legal, sumber visual, atau penerbitan operasional.
