# WORK — Rekonstruksi ITP Tanur (Batch 8)

**Status:** Rekonstruksi OCR/transkripsi sumber; belum diverifikasi terhadap PDF visual dan bukan ITP operasional yang disahkan.

**Sumber:** `MARKDOWN/pesawat-tenaga-dan-produksi/source/SOP-BIDANG-PTP.md`, halaman 68–69.

## 1. Identifikasi sumber

Materi ini merupakan perencanaan pemeriksaan dan pengujian Tanur. Halaman 68 memuat matriks ITP utama dan pemeriksaan visual; halaman 69 melanjutkan pemeriksaan visual serta uji fungsi, uji beban, NDT, dan laporan.

OCR pada halaman 68 salah/berpotensi salah menyebut dokumen pendukung `Checklist Pemeriksaan Motor Diesel`. Ini dicatat sebagai discrepancy, bukan dikoreksi diam-diam.

## 2. Rekonstruksi matriks ITP sumber

Matriks berikut adalah rekonstruksi struktur dan isi yang terbaca. Penempatan peran, frekuensi, referensi, dan witness/hold harus diverifikasi pada PDF asli karena tabel OCR kehilangan alignment kolom.

| Tahap | Unsur / aktivitas | Referensi yang tercatat | Frekuensi / tanda sumber | Catatan rekonstruksi |
|---|---|---|---|---|
| 1 | Surat permohonan | Permenaker No. 38 Tahun 2016 | Tanda peran OCR tidak utuh; P/RE tampak | Verifikasi kolom dan proses administrasi aktual |
| 2 | Review dokumen | — | — | 2.1 gambar konstruksi/instalasi; 2.2 manual book; 2.3 manufacturing data record |
| 3 | Pemeriksaan visual (essential dan non-essential) | Permenaker No. 38 Tahun 2016 | Tanda W/W/I terindikasi | Dokumen pendukung OCR menyebut checklist pemeriksaan motor diesel, discrepancy |
| 3.1 | Struktur konstruksi | — | — | Objek inspeksi |
| 3.2 | Komponen sistem pemanas | — | — | Objek inspeksi |
| 3.3 | Saluran udara dan gas buang | — | — | Objek inspeksi |
| 3.4 | Refractory/lapisan pelindung | — | — | Objek inspeksi |
| 3.5 | Komponen sistem pendingin | — | — | Objek inspeksi |
| 3.6 | Safety device | — | — | Objek inspeksi |
| 3.7 | Pengukuran dimensi | — | — | Metode/parameter belum ditentukan |
| 3.8 | Kondisi struktur luar/cat | — | — | Objek inspeksi |
| 3.9 | Kondisi label/tanda pengenal | — | — | Objek inspeksi |
| 3.10 | Debu dan karbon di sekitar tanur | — | — | OCR halaman 69 menyebut “taur pengenal”; rekonstruksi sementara konteks, verifikasi visual diperlukan |
| 4 | Uji fungsi (essential dan non-essential) | — | — | Parameter dan batas harus unit-specific |
| 4.1 | Pengukuran pembumian (Ohm) | SNI 0225-1:2020 / PUIL 2020 | 1; W/I terindikasi | Verifikasi metode, titik ukur, kriteria dan kolom |
| 4.2 | Pengukuran suhu furnace | Manual book | 1; W/I terindikasi | Verifikasi lokasi, instrumentasi, kondisi dan basis penerimaan |
| 4.3 | Pengukuran getaran | Permenaker No. 5 Tahun 2018 (OCR) | 3; W/I terindikasi | Applicability/referensi dan parameter perlu review |
| 4.4 | Pengukuran kebisingan | Permenaker No. 5 Tahun 2018 | 3; W/I terindikasi | Perlu review metode dan konteks pengukuran |
| 4.5 | Pengujian safety device | Permenaker No. 38 Tahun 2016 | 1; tanda kolom tidak utuh | Uji khusus perangkat, safe test plan dan kriteria |
| 4.6 | Pengukuran pencahayaan | Permenaker No. 5 Tahun 2018 | 3; W/I terindikasi | Review kebutuhan dan kondisi ukur |
| 5 | Uji beban | Permenaker No. 38 Tahun 2016; manual book | 1; W/I terindikasi | Sumber menyebut 25–100%; bukan parameter universal |
| 5.1 | Pengujian beban 25%–100% | — | — | Transkripsi angka sumber; tidak diadopsi sebagai test sequence/acceptance |
| 6 | Pengujian sambungan las (NDT) | Permenaker No. 38 Tahun 2016 | 1; tanda kolom tidak utuh | Metode, coverage, kriteria dan applicability belum ditentukan |
| 7 | Pembuatan laporan riksa uji | Permenaker No. 38 Tahun 2016 | 1; P/A/V terindikasi | Verifikasi workflow laporan dan approval |

## 3. Peran yang disebut dalam ITP

Transkripsi sumber pada akhir halaman 69:
- M = Manajemen Ahli K3 Bidang
- T = Teknisi Pesawat Tenaga dan Produksi
- O = Operator

Kode H/W/I/RE/P/A/V yang dijelaskan di sumber umum mengindikasikan Hold, Witness, Inspection, Review, Prepared, Approved, Verify. Pemetaan peran dan kolom pada matriks Tanur perlu diverifikasi dari tabel visual, tidak diasumsikan.

## 4. Discrepancy register Batch 8

| ID | Halaman | Masalah | Tindak lanjut |
|---|---:|---|---|
| TF-ITP-08-01 | 68 | Dokumen pendukung pemeriksaan visual menyebut “Checklist Pemeriksaan Motor Diesel” | Verifikasi template/copy-paste dan identitas checklist yang dimaksud |
| TF-ITP-08-02 | 68–69 | Alignment kolom peran, referensi, frekuensi, H/W/I/RE/P/A/V rusak oleh OCR | Verifikasi PDF visual dan rekonstruksi tabel secara akurat |
| TF-ITP-08-03 | 69 | “Debu dan karbon di sekitar taur pengenal” | Verifikasi teks visual; rekonstruksi sementara sebagai area tanur, jangan finalisasi |
| TF-ITP-08-04 | 69 | Uji beban 25%–100% tanpa basis/unit-specific detail | Jangan adopsi sebagai metode universal; review desain, OEM, proses, risk assessment dan test criteria |
| TF-ITP-08-05 | 69 | NDT sambungan las tidak menetapkan metode/coverage/kriteria | Tetapkan per konstruksi, lokasi, metode dan standar yang relevan |
| TF-ITP-08-06 | 69 | Pengukuran suhu, getaran, kebisingan, pencahayaan dan grounding tidak menyertakan parameter lengkap | Validasi metode, alat, kondisi, titik ukur dan basis penerimaan |
| TF-ITP-08-07 | 68–69 | Frekuensi “1” dan “3” tidak jelas satuan/konteks | Verifikasi kolom dan definisi frekuensi pada sumber |

## 5. Catatan teknis dan batas

- Matriks ITP ini belum menjadi rencana inspeksi operasional; tidak menetapkan kriteria penerimaan, test method, hold point, witness point atau frekuensi definitif.
- ITP Tanur harus disesuaikan dengan jenis dan desain furnace, risiko, OEM, regulasi/standar yang berlaku, serta metode yang disetujui.
- Uji beban 25%–100% yang tertulis di sumber tidak dianggap berlaku universal.
- Tidak mengintegrasikan discrepancy atau catatan rekonstruksi ini ke naskah SOP terkendali.
- Rekonstruksi berbasis OCR; verifikasi visual PDF dan technical review masih diperlukan.
