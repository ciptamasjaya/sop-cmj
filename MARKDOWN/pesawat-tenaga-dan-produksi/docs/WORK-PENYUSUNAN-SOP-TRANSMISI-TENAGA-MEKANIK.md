# Dokumen Kerja — Penyusunan SOP Riksa Uji Transmisi Tenaga Mekanik

> Dokumen kerja ini mencatat sumber, keputusan rekonstruksi, dan validasi terbuka. Bukan SOP, bukan ITP, bukan checklist, dan bukan instruksi operasional.

## 1. Tujuan

Merekonstruksi SOP khusus riksa uji transmisi tenaga mekanik dari materi sumber PTP halaman 47–67 dan menyelaraskannya dengan SOP Payung PTP serta SOP khusus Mesin Perkakas dan Produksi.

## 2. Sumber internal yang ditinjau

- `../source/SOP-BIDANG-PTP.md`, halaman 47–48: ITP transmisi tenaga mekanik.
- `../source/SOP-BIDANG-PTP.md`, halaman 49–61: sampul dan prosedur riksa uji transmisi tenaga mekanik.
- `../source/SOP-BIDANG-PTP.md`, halaman 62–64: formulir/checklist pemeriksaan dan pengujian.
- `../source/SOP-BIDANG-PTP.md`, halaman 65–67: JSA transmisi tenaga mekanik.
- `../sop/SOP-PAYUNG-PESAWAT-TENAGA-DAN-PRODUKSI.md`: prinsip umum dan tata kelola lintas kelompok PTP.
- `../sop/SOP-RIKSA-UJI-MESIN-PERKAKAS-DAN-PRODUKSI.md`: pola SOP khusus dan ketentuan harmonisasi.

## 3. Dasar klasifikasi dan ruang lingkup

Permenaker 38/2016 Pasal 84 mendefinisikan transmisi tenaga mekanik sebagai bagian peralatan mesin untuk memindahkan daya/gerakan dari penggerak mula ke pesawat/mesin lain, meliputi transmisi sabuk, rantai, dan roda gigi. Pasal 85–89 memuat ketentuan khusus terutama untuk ruang transmisi sabuk, perlindungan bagian transmisi, peregang/pengatur tegangan, serta pengungkit/pelepas sabuk. Pasal 90–92 mengatur transmisi yang menyatu dengan PTP, pemilihan roda gigi, dan rumah transmisi.

Rujukan sumber regulasi:
- JDIH Kemnaker, Permenaker 38/2016: https://jdih.kemnaker.go.id/asset/data_puu/permen_38_2016.pdf
- Database Peraturan BPK, Permenaker 38/2016: https://peraturan.bpk.go.id/Download/138027/Kemnaker%20No.%2038%20Tahun%202016.pdf

## 4. Temuan audit sumber dan keputusan rekonstruksi

1. Sampul halaman 49 menunjukkan identitas 009.8-SOP-CMJ-003 untuk Transmisi Tenaga Mekanik, revisi 005 dan tanggal efektif yang tercantum 12 Desember 2024; belum diverifikasi visual terhadap PDF.
2. Header isi halaman 50–61 justru menyebut 009.8-SOP-CMJ-001 Penggerak Mula, meskipun isi membahas transmisi tenaga mekanik. Konflik ini tidak disalin sebagai identitas SOP baru; harus diverifikasi dan diselesaikan pada document control.
3. Prosedur sumber menyebut pemeriksaan berkala paling lama satu tahun dan pengujian paling lama lima tahun. Angka tersebut tidak diadopsi sebagai ketentuan SOP ini sebelum dasar hukum, status peraturan, klasifikasi unit, dan applicability diverifikasi.
4. ITP sumber menyebut pengujian beban 25–100%; prosedur sumber juga menyebut tahapan 25%, 50–75%, 100%, dan durasi 10–30 menit. Angka dan durasi tersebut tidak diadopsi sebagai ketentuan universal. Uji beban hanya boleh direncanakan jika dasar, metode, kapasitas, kriteria, dan pengamanan spesifik telah dibuktikan.
5. ITP mencantumkan grounding, RPM poros, getaran, kebisingan, safety device, pencahayaan, NDT, dan uji beban. Tidak semua item merupakan pemeriksaan wajib untuk semua jenis transmisi; applicability ditetapkan per unit.
6. Checklist halaman 62–64 mencakup data umum/teknis, konstruksi dasar, poros, bearing, coupling, roda gigi, spi/key, rantai, sabuk, puli, pelumasan, pengatur kecepatan, safety device, serta item NDT/pengujian. Susunan tabel OCR tidak cukup untuk membuktikan seluruh kolom dan simbol; verifikasi PDF visual masih diperlukan.
7. JSA halaman 65–67 teridentifikasi sebagai dokumen terpisah. Materi bahayanya mencakup review dokumen, visual, uji fungsi, uji beban, NDT, safety device, dan housekeeping. JSA sumber perlu direvisi sesuai metode, energi berbahaya, LOTO, serta kondisi unit aktual sebelum dipakai.
8. SOP hasil rekonstruksi menambahkan pemisahan yang jelas antara belt, chain, dan gear drive; antarmuka dengan mesin induk; inspeksi statis/dinamis; guarding; pengujian khusus; dan penanganan temuan.
9. Angka teknis, toleransi keausan, elongasi, backlash, alignment, vibration limit, temperatur, serta acceptance criteria tidak ditetapkan tanpa basis OEM/standar/regulasi spesifik.

## 5. Perubahan arsitektur dokumen

- Naskah prosedur hasil rekonstruksi ditempatkan di folder `../sop/`.
- Dokumen kerja, peta sumber, audit, dan keputusan editorial tetap ditempatkan di folder `docs/`.
- ITP, checklist, JSA, dan lembar ukur tidak digabung ke dalam SOP; masing-masing harus menjadi dokumen terkendali terpisah.
- SOP khusus ini ditautkan ke SOP Payung PTP dan harus ditinjau silang dengan SOP kelompok PTP lainnya.

## 6. Validasi yang masih terbuka

- [ ] Verifikasi visual PDF sumber halaman 47–67, khususnya sampul, header/footer, tabel ITP, checklist, serta JSA.
- [ ] Konfirmasi identitas dokumen 009.8-SOP-CMJ-003, revisi, tanggal efektif, dan konflik header 009.8-SOP-CMJ-001 pada halaman isi.
- [ ] Review SME untuk inspeksi belt drive, chain drive, gear drive, shaft, bearing, coupling, lubrication, alignment, dan guarding.
- [ ] Verifikasi ketentuan Pasal 84–92 terhadap naskah regulasi resmi dan perubahan peraturan yang berlaku.
- [ ] Tetapkan standar/OEM dan acceptance criteria untuk elongasi rantai, keausan sabuk/puli, backlash, alignment, run-out, getaran, temperatur, dan NDT.
- [ ] Validasi kebutuhan dan metode pengujian dinamis serta uji beban untuk masing-masing konfigurasi.
- [ ] Review JSA, LOTO, zona eksklusi, start otomatis/remote, energi tersimpan, dan prosedur tanggap darurat.
- [ ] Susun ITP, checklist per jenis transmisi, lembar ukur, dan JSA terkendali sebagai dokumen terpisah.
- [ ] Tetapkan nomor dokumen, revisi, pemilik, reviewer, approver, tanggal berlaku, dan retensi.

## 7. Batas status

Dokumen SOP merupakan draft hasil rekonstruksi desk review. Pekerjaan ini tidak membuktikan bahwa sumber PDF telah diverifikasi visual, seluruh metode/kriteria tervalidasi, atau dokumen telah disetujui. SOP dan dokumen pendukung tidak boleh digunakan secara operasional sebelum review teknis/legal dan persetujuan formal selesai.
