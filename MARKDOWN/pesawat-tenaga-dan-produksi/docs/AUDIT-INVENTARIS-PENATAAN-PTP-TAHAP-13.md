# Audit Inventaris dan Rencana Penataan PTP — Tahap 13

> Tahap ini merupakan inventarisasi desk-review terhadap transkripsi Markdown `../source/SOP-BIDANG-PTP.md` (sekitar 174 KB / 139 penanda halaman). Tidak ada checklist sumber yang dihapus atau digantikan. Penamaan kategori dan pembagian halaman di bawah adalah peta kerja awal; verifikasi terhadap PDF sumber diperlukan sebelum menetapkan batas/identitas setiap form.

## 1. Temuan struktur

Dokumen PTP saat ini bukan satu SOP prosedural tunggal. Ia menggabungkan:
- lembar perencanaan inspeksi (ITP) dan matriks pemeriksaan/pengujian;
- SOP induk pemeriksaan dan pengujian (prosedur, peran, peralatan, alur);
- metode inspeksi visual, pengukuran, running/function test, load/performance test dan NDT;
- checklist/formulir teknis dengan data umum, data teknis, pemeriksaan, pengujian, pengukuran, kesimpulan dan rekomendasi;
- JSA pekerjaan (bagian akhir transkripsi).

## 2. Peta segmentasi sementara

| Segmen sumber | Peta awal | Isi/elemen yang terdeteksi | Tindakan |
|---|---|---|---|
| Hal. 1–46 | Form ITP dan prosedur awal / kelompok mesin perkakas | Matriks dokumen, visual, pengukuran, fungsi, NDT, load test; SOP induk; JSA dan checklist | Cocokkan identitas peralatan dan batas form dengan PDF; jangan memecah atau menghapus data checklist |
| Hal. 47–67 | Kelompok transmisi | Review dokumen; konstruksi, pelumasan, safety device, dimensi, kebersihan, grounding, getaran/kebisingan, test dan checklist | Inventaris khusus transmisi; evaluasi pengujian berdasarkan risiko dan manual |
| Hal. 68–102 | Kelompok furnace/mesin pemanas (identifikasi sementara) | Struktur, sistem pemanas, udara/gas buang, refractory, pendingin, safety device, suhu, test dan checklist | Verifikasi judul/jenis unit pada PDF; bahaya panas, gas, burner dan energi |
| Hal. 103–111 | Kelompok mesin diesel/penggerak berbahan bakar | Struktur, pelumasan, bahan bakar, pendingin, safety device, putaran, grounding, pengujian dan checklist | Pisahkan kebutuhan inspeksi dan running test; verifikasi identitas dokumen |
| Hal. 112–136 | Lampiran/form mesin penggerak/turbin | Form-form turbin steam, gas, air dan angin terindikasi pada bagian akhir; aspek struktur, piping, rotor/stator/blade, safety device, NDT, fungsi dan pengukuran | Peta form per jenis turbin dari PDF; review keselamatan dan metode uji secara khusus |
| Hal. 137–139 | JSA Penggerak Mula | JSA review dokumen, visual, uji fungsi/beban, NDT, safety device, penutupan pekerjaan dan PPE | Periksa keterkaitan JSA dengan SOP dan kondisi lapangan; jangan dianggap berlaku untuk seluruh mesin PTP |

## 3. Materi teknis yang dipertahankan

- Checklist pemeriksaan dan pengujian yang memuat data identitas, kapasitas, konfigurasi, kondisi, hasil, keterangan dan kesimpulan.
- Matriks ITP serta peran H/W/I/RE/P/A/V.
- Detail komponen dan sub-komponen yang terdaftar pada checklist.
- Metode NDT (PT/MT) sebagai instruksi umum, dengan batasan bahwa prosedur, kualifikasi, material, teknik, interpretasi dan acceptance criteria harus merujuk basis teknis yang sesuai.
- JSA, equipment list, formulir hasil, catatan/penanda halaman sumber.

## 4. Isu substansial yang perlu ditangani

1. **Identitas dan batas scope:** transkripsi memakai header/identitas yang tidak konsisten dan ada materi yang tampaknya berasal dari form atau SOP berbeda. Konfirmasi terhadap PDF asli.
2. **Klasifikasi essential/non-essential:** penetapan kategorinya perlu basis regulasi, risk assessment dan engineering; tidak boleh menjadi asumsi universal.
3. **Uji beban 25–100% / maksimum:** frasa generik tidak otomatis berlaku pada seluruh mesin perkakas/produksi. Uji harus ditentukan dari jenis mesin, fungsi, metode OEM/standar dan risiko; jangan melakukan load test yang tidak sesuai desain.
4. **Running test:** perlu prasyarat, guarding, area aman, energi terkendali, operator, abort criteria, monitoring dan restoration yang jelas.
5. **NDT:** metode, coverage, teknik, acceptance dan report harus dirujuk ke prosedur/standar/material yang relevan; tidak setiap komponen wajib NDT.
6. **Pengukuran:** grounding, vibration, temperature, speed, noise, lighting, electrical values dan dimensional measurements perlu metode, kondisi, alat ukur, uncertainty/validity dan acceptance source; angka tidak boleh diseragamkan tanpa basis.
7. **LOTO dan safe state:** perlukan pembedaan pemeriksaan kondisi shutdown dari pemeriksaan running, stored energy, interlock dan test yang memang memerlukan energisasi.
8. **Form dan dokumen:** struktur form, ID, revision, result field, disposition, traceability dan cross-reference perlu konsistensi; transkripsi/OCR dan salah istilah perlu diperbaiki dengan PDF sebagai sumber.
9. **Peraturan/reference:** status dan relevansi setiap regulasi/standard perlu diperiksa sebelum direvisi atau digunakan; jangan menyatakan referensi mutakhir tanpa verifikasi.
10. **Validasi:** review SME/OEM, site walkdown, test safety, field trial, approval dan document control tetap diperlukan.

## 5. Strategi penataan

- Tahap pertama: buat indeks/daftar jenis mesin, form dan halaman sumber dari PDF; validasi peta segmentasi.
- Tahap berikutnya: susun SOP induk PTP yang mengatur workflow, roles, prerequisites, safety, methods selection, reporting/disposition dan document control—tanpa mengulang checklist spesifik.
- Selanjutnya: pisahkan/tautkan instruksi teknis per keluarga mesin, berdasarkan inventaris dan prioritas risiko, bukan menulis ulang seluruh checklist sekaligus.
- Pertahankan transkripsi sumber dan checklist sampai hasil rekonstruksi dikonfirmasi; lakukan perubahan per batch, branch dan PR.
- Jangan mengklaim draft memenuhi atau menyertifikasi alat; hasil riksa uji dan statutory requirements harus diputuskan personel kompeten dan sesuai regulasi.

## 6. Checklist audit lanjutan

- [ ] Identifikasi semua nama jenis mesin/form dan halaman berdasarkan PDF.
- [ ] Cocokkan semua form/checklist dengan transkripsi Markdown, OCR, tabel dan item yang hilang.
- [ ] Identifikasi redundansi, pertentangan, generic load test, measurement criteria dan referensi.
- [ ] Buat arsitektur SOP induk vs instruksi teknis vs ITP/checklist vs JSA/report.
- [ ] Susun batch penataan dengan prioritas berdasarkan risiko dan kebutuhan operasional.
- [ ] Review teknis, field validation, approval dan document control.

## 7. Status

Tahap 13 menutup inventarisasi awal desk-level dan mengusulkan strategi penataan. Belum ada checklist PTP yang direkonstruksi atau divalidasi. Peta segmentasi bersifat sementara dan harus diverifikasi ke PDF sumber.
