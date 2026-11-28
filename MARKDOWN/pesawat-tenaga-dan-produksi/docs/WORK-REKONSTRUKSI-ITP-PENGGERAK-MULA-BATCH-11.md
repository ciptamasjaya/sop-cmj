# WORK — Rekonstruksi ITP Penggerak Mula (Batch 11)

**Status:** Rekonstruksi OCR/transkripsi; bukan ITP terkendali dan belum diverifikasi visual pada PDF sumber.

**Sumber:** `MARKDOWN/pesawat-tenaga-dan-produksi/source/SOP-BIDANG-PTP.md`, halaman 103–104.

## 1. Batas dan konteks segmen

Materi Penggerak Mula dimulai pada halaman 103 dengan rencana pemeriksaan dan pengujian (ITP), halaman 105–116 merupakan SOP 12 halaman, halaman 117 dan seterusnya memuat form/checklist unit spesifik (OCR awal: Motor Diesel, Turbin Uap, Turbin Gas, Turbin Air, Turbin Angin), dan halaman 137–139 JSA Penggerak Mula. Segmen ITP di sini dibatasi pada halaman 103–104.

## 2. Rekonstruksi identitas ITP (hal. 103)

- Judul: Perencanaan Pemeriksaan dan Pengujian Penggerak Mula.
- Pelaksana riksa uji: PT Cipta Mas Jaya; rencana pemeriksaan/pengujian pertama; pemilik.
- Field: jenis kegiatan (riksa uji pertama), jenis, nomor, merk/kapasitas, model/no. seri, tanggal.
- Kode kategori yang tercantum: H = Hold; W = Witness; I = Inspection; RE = Review; P = Prepared; A = Approved; V = Verify.
- Kolom tabel OCR: No; uraian riksa/uji; referensi/kriteria; frekuensi riksa uji; kategori riksa uji (Peraturan, Standard, Pemilik, PJK3, Ahli Naker/Pengawas; M/T/O); dokumen pendukung; keterangan.

## 3. Rekonstruksi isi ITP

| No/aktivitas | Referensi/kriteria terbaca | Frekuensi OCR | Kategori/role OCR | Dokumen pendukung |
|---|---|---|---|---|
| 1. Surat Permohonan | Permenaker No. 38 Tahun 2016 | Tidak jelas/“-” | P pada kolom tertentu; RE pada kolom lain (alignment perlu verifikasi) | Manual Book |
| 2. Review Dokumen | Sub-aktivitas: 2.1 Gambar konstruksi/instalasi; 2.2 Manual Book; 2.3 Manufacturing Data Record | OCR tidak teridentifikasi | Tidak teridentifikasi | Tidak teridentifikasi |
| 3. Pemeriksaan Visual (Essential dan Non Essential) | Permenaker No. 38 Tahun 2016 | “-” | W/W/I pada kolom yang alignment-nya perlu verifikasi | Checklist Pemeriksaan Penggerak Mula |
| 3.1–3.10 | Struktur konstruksi; komponen sistem pelumasan; bahan bakar; pendingin; safety device; pengukuran dimensi; kebersihan mesin dan area; kondisi fisik exterior; pemeriksaan kabel pendukung; label/tanda pengenal | — | Induk pemeriksaan visual | Checklist |
| 4. Uji Fungsi (Essential dan Non Essential) | Referensi individual di bawah | OCR mencantumkan frekuensi 1, 2, 3 tetapi alignment perlu verifikasi | W/I/kolom lainnya tidak dapat dipastikan pada seluruh baris | PUIL 2020/manual book/kolom kosong sesuai OCR |
| 4.1 Pengukuran pembumian (Ohm) | SNI 0225-1:2020 | “1” OCR | W/I (alignment perlu verifikasi) | PUIL 2020 |
| 4.2 Pengukuran putaran poros diesel (rpm) | Manual Book | “1” OCR | W/I (alignment perlu verifikasi) | Manual Book |
| 4.3 Pengukuran getaran | ISO 2372 | “2” OCR | W/I (alignment perlu verifikasi) | — |
| 4.4 Pengukuran kelistrikan | Permenaker No. 38 Tahun 2016; PUIL 2020/SNI 0225-1:2020 | Tidak terbaca | W/I (alignment perlu verifikasi) | PUIL 2020 |
| 4.5 Pengukuran kebisingan | Permenaker No. 5 Tahun 2018 | “3” OCR | W/I (alignment perlu verifikasi) | — |
| 4.6 Pengujian safety device | Permenaker No. 38 Tahun 2016 | “1” OCR | Tidak teridentifikasi | — |
| 4.7 Pengukuran pencahayaan | Permenaker No. 5 Tahun 2018 | “3” OCR | W/I (alignment perlu verifikasi) | — |
| 5. Uji Beban | Pengujian beban 25%–100%; Permenaker No. 38 Tahun 2016 | “1” OCR | W/I (alignment perlu verifikasi) | Manual Book |
| 6. Pengujian NDT (jika diperlukan) | Permenaker No. 38 Tahun 2016 | “1” OCR | Tidak teridentifikasi | — |
| 7. Pembuatan laporan riksa uji | Permenaker No. 38 Tahun 2016 | “1” OCR | P/A/V pada kolom tertentu, alignment perlu verifikasi | Hasil Riksa Uji |

**Role legend OCR:** M = Manajemen; T = Teknisi Pesawat Tenaga dan Produksi; O = Operator. Teks akhir halaman menampilkan “Ahli K3 Bidang” (kelanjutan mungkin terpotong/format perlu verifikasi).

## 4. Discrepancy register

| ID | Isu | Tindak lanjut |
|---|---|---|
| PM-ITP-11-01 | Alignment role, witness/inspection/review/approval dan kolom kategori tidak utuh dalam OCR | Verifikasi visual layout asli, tanda dan posisi setiap kategori |
| PM-ITP-11-02 | Frekuensi berupa angka 1/2/3 dan dash tanpa definisi konteks pada OCR | Jangan interpretasikan sebagai interval kalender atau interval universal; verifikasi legenda dan basisnya |
| PM-ITP-11-03 | Pengukuran putaran poros diesel dan frekuensi pada ITP generic penggerak mula | Validasi applicability berdasarkan unit/type; jangan otomatis digunakan untuk seluruh penggerak mula |
| PM-ITP-11-04 | Referensi standar dan regulasi pada template | Verifikasi versi, applicability, status berlaku dan konteks setiap referensi sebelum ITP operasional |
| PM-ITP-11-05 | Uji beban 25–100% dan frekuensi “1” OCR | Source claim; bukan parameter/interval universal. Rencana uji harus berdasar unit, OEM, regulasi dan risk assessment |
| PM-ITP-11-06 | NDT ditulis “jika diperlukan” tetapi metode, komponen, coverage dan criteria tidak terinci | Perlu keputusan teknik yang terdokumentasi berdasarkan unit, material, indikasi dan metode yang sesuai |
| PM-ITP-11-07 | Surat permohonan dan LHPP serta sign-off | Verifikasi workflow administratif dan role di sumber; bukan bentuk approval baru |
| PM-ITP-11-08 | Field unit (jenis, merk, kapasitas, model/serial, tanggal) | Verifikasi posisi field dan format form |

## 5. Technical review — bukan isi asli

- ITP template tidak boleh dianggap blanket plan untuk semua motor bakar, turbin atau tipe penggerak mula.
- Applicability tiap pengukuran/test harus ditentukan dari desain unit, fungsi, konfigurasi, manual/OEM, regulasi/standar yang applicable, scope dan assessment.
- Frekuensi OCR “1/2/3” tidak diubah menjadi interval atau frekuensi inspeksi; makna harus dipastikan terlebih dahulu.
- Load test, NDT, pengujian safety-device dan pengukuran listrik memerlukan rencana, metode, kompetensi, kondisi aman, parameter, criteria dan evidence yang terdefinisi.
- Dokumen ini adalah rekonstruksi WORK, bukan ITP operasional yang disahkan.

## 6. Batas pekerjaan

Rekonstruksi hanya halaman 103–104. SOP halaman 105–116, checklist per unit halaman 117 dan seterusnya, serta JSA halaman 137–139 ditangani dalam batch terpisah, agar dokumen WORK tidak bercampur atau melompati segmen.
