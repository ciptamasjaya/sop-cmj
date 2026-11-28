# Dokumen Kerja — Implementasi Checklist Mesin Perkakas dan Produksi (Tahap 2)

> **Jenis:** catatan kerja dan traceability rekonstruksi. Bukan SOP, bukan formulir pemeriksaan, dan bukan persetujuan penggunaan. Formulir operasional berada terpisah di `../forms/`.

> **Pembaruan status (28 November 2026):** setelah tujuh checklist di-merge ke `main`, labelnya diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL". Peninjauan struktural tidak menggantikan verifikasi visual PDF, review SME, atau persetujuan formal.

## 1. Dasar pekerjaan

Tahap ini menindaklanjuti audit penerapan Bab 7.3 pada empat SOP khusus. Ruang lingkup tahap 2 dibatasi pada tujuh checklist mesin perkakas/produksi yang teridentifikasi dalam transkripsi sumber:

- Bubut (konvensional/CNC), halaman 16–19.
- Frais, halaman 20–23.
- Molding, halaman 24–27.
- Sekrap, halaman 28–31.
- Bor, halaman 32–35.
- Gerinda, halaman 36–39.
- Gergaji, halaman 40–43.

Acuan rekonstruksi:
- `../source/SOP-BIDANG-PTP.md`, halaman yang disebut pada setiap form.
- `INVENTARIS-FORM-CHECKLIST-PTP-BATCH-2.md`.
- `WORK-REKONSTRUKSI-CHECKLIST-MP-BATCH-3.md`.
- `WORK-REKONSTRUKSI-CHECKLIST-MP-BATCH-3-LANJUTAN.md`.
- `WORK-REKONSTRUKSI-CHECKLIST-MP-BATCH-4.md`.
- `WORK-REKONSTRUKSI-CHECKLIST-MP-BATCH-5.md`.

Dokumen kerja Batch 3–5 tetap dipertahankan sebagai jejak rekonstruksi dan discrepancy. Dokumen tersebut tidak dipindahkan ke `forms/` dan tidak diperlakukan sebagai checklist operasional.

## 2. Artefak formulir yang dibuat

| ID | Formulir | Halaman sumber | File di forms |
|---|---|---:|---|
| MP-01 | Mesin bubut konvensional/CNC | 16–19 | `../forms/FORM-PTP-MP-01-CHECKLIST-MESIN-BUBUT.md` |
| MP-02 | Mesin frais | 20–23 | `../forms/FORM-PTP-MP-02-CHECKLIST-MESIN-FRAIS.md` |
| MP-03 | Mesin molding | 24–27 | `../forms/FORM-PTP-MP-03-CHECKLIST-MESIN-MOLDING.md` |
| MP-04 | Mesin sekrap | 28–31 | `../forms/FORM-PTP-MP-04-CHECKLIST-MESIN-SEKRAP.md` |
| MP-05 | Mesin bor | 32–35 | `../forms/FORM-PTP-MP-05-CHECKLIST-MESIN-BOR.md` |
| MP-06 | Mesin gerinda | 36–39 | `../forms/FORM-PTP-MP-06-CHECKLIST-MESIN-GERINDA.md` |
| MP-07 | Mesin gergaji | 40–43 | `../forms/FORM-PTP-MP-07-CHECKLIST-MESIN-GERGAJI.md` |

Setiap formulir memiliki identitas pekerjaan/unit, data teknis, matriks pemeriksaan, pengukuran/pengujian, rekaman kelistrikan bila applicable, temuan, keterbatasan, kesimpulan, dan review/pengesahan. Setiap item perlu diisi sesuai konfigurasi aktual; status N/A, NI, atau HOLD harus diberi alasan.

## 3. Prinsip rekonstruksi dan penguatan

1. Item teknis yang terbaca dari sumber dipertahankan sejauh dapat diidentifikasi.
2. Ejaan dan tata letak dinormalisasi secara terbatas; istilah teknis yang ambigu tetap ditandai untuk verifikasi.
3. Kolom hasil diperkuat agar memuat metode, kondisi, referensi/kriteria, hasil aktual dan satuan, bukti, serta tindak lanjut.
4. Kriteria penerimaan, toleransi, nilai setting, frekuensi, beban/durasi pengujian, dan batas keselamatan tidak dibuat atau diasumsikan oleh rekonstruksi ini.
5. Pengujian hanya dilakukan jika applicable, masuk scope/ITP, metode dan kriteria disetujui, instrumen sesuai, personel kompeten tersedia, dan kondisi aman.
6. Checklist bukan pengganti ITP, JSA, LOTO/izin kerja, prosedur teknis, manual OEM, atau keputusan pejabat/otoritas berwenang.
7. Pengukuran kebisingan dan pencahayaan dicatat hanya bila termasuk scope lingkungan kerja; jangan disamakan dengan kriteria teknis mesin tanpa dasar yang sesuai.

## 4. Discrepancy yang wajib diselesaikan

| ID | Form / halaman | Isu | Tindakan sebelum penerbitan |
|---|---|---|---|
| MP-02-D01 | Frais, 21 | Item handle meja vertikal muncul dua kali pada OCR | Verifikasi PDF visual; jangan menebak item kedua |
| MP-03-D01 | Molding, 24 | Judul spesifikasi tertulis “Mesin Frais” pada bagian spesifikasi mesin molding | Verifikasi PDF visual dan koreksi berdasarkan sumber resmi |
| MP-03-D02 | Molding, 24–26 | Unit/nomenklatur tekanan injeksi, tekanan injector, berat meja, dan sistem hidrolik perlu klarifikasi | Cocokkan PDF, nameplate, OEM, dan reviewer |
| MP-04-D01 | Sekrap, 29 | Penomoran subitem rangka menggunakan e/f | Verifikasi layout sumber; jangan mengubah makna |
| MP-05-D01 | Bor, 32 | Kecepatan potong maksimum tercatat rpm | Verifikasi unit/parameter terhadap PDF dan OEM |
| MP-06-D01 | Gerinda, 36–38 | Kecepatan potong, ukuran/jumlah flensa, diameter flensa, dan jarak ragum ke roda perlu klarifikasi | Verifikasi PDF dan review spesialis mesin gerinda |
| MP-06-D02 | Gerinda, 36–39 | Perlindungan roda, flensa, guard, kecocokan rating kecepatan roda/mesin memerlukan review keselamatan prioritas | Review desain/OEM/standar dan metode aman |
| MP-07-D01 | Gergaji, 40 | Kecepatan mata potong/rantai dan kecepatan potong tercatat mm/s | Verifikasi unit/parameter terhadap PDF dan OEM |
| MP-07-D02 | Gergaji, 40 | Field “merek/tahun pembuatan mm” tampak tercampur OCR | Verifikasi PDF |
| MP-01-D01 | Bubut, 16–18 | Field engine utama, unit, sumbu/meja, istilah sleeper/cross dan safety gear ambigu | Verifikasi PDF, desain unit, dan OEM |
| MP-ALL-D01 | Semua, 17–42 | Tabel listrik OCR tidak mempertahankan susunan kolom secara utuh | Validasi format tabel dan metode ukur oleh personel listrik kompeten |
| MP-ALL-D02 | Semua | Kolom sumber “Baik/Buruk” tidak menyediakan acceptance criteria | Tetapkan kriteria tertelusur dari regulasi, desain/OEM, standar dan prosedur yang berlaku |

## 5. Dokumen yang diperbarui untuk integrasi

- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`: §12.2 ditautkan ke tujuh checklist khusus.
- `../forms/FORM-PTP-04-CHECKLIST-PEMERIKSAAN.md`: ditambahkan indeks tujuh turunan checklist Mesin Perkakas dan Produksi.
- `MARKDOWN/README.md`: indeks formulir diperluas dengan tujuh checklist khusus.

Tautan tersebut membantu traceability dan pemilihan dokumen. Tautan tidak mengubah status "telah ditinjau, belum disetujui" menjadi approved.

## 6. Status dan gate lanjutan

- [x] Rekonstruksi tujuh struktur checklist berdasarkan transkripsi halaman 16–43.
- [x] Memisahkan tujuh checklist sebagai artefak di `forms/`.
- [x] Menambahkan kolom metode, kriteria, hasil aktual, bukti, status dan tindak lanjut.
- [x] Menautkan checklist pada SOP khusus dan indeks FORM-PTP-04/README.
- [ ] Verifikasi visual setiap halaman PDF asli.
- [ ] Konfirmasi nomenklatur dan parameter yang ambigu dengan OEM/drawing/nameplate.
- [ ] Pemetaan per item ke ketentuan regulasi dan standar yang berlaku.
- [ ] Review SME per jenis mesin, termasuk review keselamatan khusus mesin gerinda.
- [ ] Uji keterpakaian formulir dan persetujuan formal document control.

**Kesimpulan status:** tujuh checklist hasil rekonstruksi sudah dibuat sebagai artefak terpisah dan telah ditinjau secara struktural; labelnya adalah "TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL". Tahap rekonstruksi dokumen selesai untuk cakupan halaman 16–43, tetapi validasi sumber dan persetujuan teknis belum selesai. Tidak ada formulir yang dinyatakan berlaku operasional.
