# Dokumen Kerja — Implementasi Checklist Transmisi Tenaga Mekanik (Tahap 3/5)

> Catatan implementasi dan traceability; bukan SOP dan bukan formulir operasional. Checklist aktual ditempatkan terpisah di `../forms/`.

> **Pembaruan status (29 November 2026):** setelah tiga checklist di-merge ke `main`, labelnya diselaraskan menjadi "TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL". Peninjauan struktural tidak menggantikan verifikasi visual PDF, review SME, atau persetujuan formal.

## 1. Dasar dan ruang lingkup
- Sumber: `../source/SOP-BIDANG-PTP.md`, halaman 62–64 (form/checklist transmisi).
- Rekonstruksi awal: `WORK-REKONSTRUKSI-TRANSMISI-FORM-JSA-BATCH-6.md`.
- SOP khusus: `../sop/SOP-RIKSA-UJI-TRANSMISI-TENAGA-MEKANIK.md`.
- Tipe: transmisi sabuk, rantai, dan roda gigi/gearbox.
- Halaman 65–67 merupakan JSA sumber dan tetap dokumen kerja/rujukan terpisah.

## 2. Formulir yang dibuat
| Kode | Formulir | Fokus |
|---|---|---|
| TM-01 | `../forms/FORM-PTP-TM-01-CHECKLIST-TRANSMISI-SABUK.md` | Sabuk, puli, alur, alignment, tension, idler/tensioner, guard |
| TM-02 | `../forms/FORM-PTP-TM-02-CHECKLIST-TRANSMISI-RANTAI.md` | Rantai, pin/bush/roller, elongasi, sprocket, alignment, slack, pelumasan |
| TM-03 | `../forms/FORM-PTP-TM-03-CHECKLIST-TRANSMISI-RODA-GIGI.md` | Gear pair, kondisi gigi, backlash, pola kontak, poros, bearing, gearbox |

## 3. Prinsip rekonstruksi
1. Item sumber halaman 62–64 dipertahankan sebagai dasar lintas tipe: support, klem, bearing/dudukan, baut, housing, anchor bolt, poros, coupling, gear, pengunci, rantai, sabuk, puli, pelumasan, indikator, grounding dan emergency stop.
2. Item khusus dipisah agar item yang tidak applicable tidak dipaksakan pada semua konfigurasi.
3. Kolom “Baik/Buruk” sumber tidak dijadikan acceptance criteria. Form menyediakan metode, kondisi, referensi/kriteria, hasil aktual, bukti dan tindak lanjut.
4. Tidak menetapkan batas tension, elongasi, backlash, run-out, alignment, clearance, temperatur, getaran, keausan, beban atau interval.
5. Kriteria harus ditelusurkan ke regulasi, drawing/desain, manual OEM, standar relevan dan prosedur yang disetujui.
6. Angka uji beban 25–100% pada transkripsi bukan ketentuan universal.
7. NDT dipisahkan dari uji fungsi, kebisingan, pencahayaan dan grounding yang tercampur dalam heading OCR.
8. JSA halaman 65–67 bukan satu-satunya kontrol: LOTO, verifikasi energi nol, energi tersimpan, guard, exclusion zone, koordinasi operator dan stop/abort criteria harus dikaji per lokasi.

## 4. Discrepancy dan gate validasi
| ID | Halaman | Isu | Tindak lanjut |
|---|---:|---|---|
| TM-B6-01 | 62 | “Portable / Station” tidak jelas | Verifikasi PDF visual |
| TM-B6-02 | 62 | Field sertifikat juru las | Tentukan applicability |
| TM-B6-03 | 62 | Klasifikasi perpindahan manual/otomatis | Verifikasi terminologi |
| TM-B6-04 | 63 | Istilah pengunci gear “Spi” | Verifikasi PDF/nomenklatur |
| TM-B6-05 | 63 | Safety valve pada sistem pelumasan | Konfirmasi fungsi/applicability |
| TM-B6-06 | 63 | Indikator getaran/tekanan/putaran/temperatur | Konfirmasi instrumentasi aktual |
| TM-B6-07 | 64 | Heading NDT mencampur uji fungsi, kebisingan, pencahayaan, grounding | Pisahkan klasifikasi |
| TM-B6-08 | 64 | Tabel listrik dan singkatan OCR rusak | Verifikasi visual; jangan menebak |
| TM-B6-09 | 63–64 | Pilihan Baik/Buruk tanpa kriteria | Tetapkan kriteria tertelusur |
| TM-B6-10 | 65–66 | JSA tidak menyebut LOTO/zero-energy eksplisit | Integrasikan prosedur lokasi |
| TM-B6-11 | 65–66 | Uji fungsi/beban berisiko bagian berputar dan energi tersimpan | Tetapkan zona, guard, stop/abort |
| TM-B6-12 | 66 | Instruksi matikan mesin manual saat safety device gagal | Validasi metode penghentian aman |
| TM-B6-13 | 65–67 | JSA generik | Adaptasi tipe/lokasi/task |
| TM-B6-14 | 67 | OCR “ketel pack” | Verifikasi PDF |
| TM-B6-15 | 62–67 | Header, identitas dan sign-off | Verifikasi PDF/document control |

## 5. Integrasi dan status
Checklist TM-01–TM-03 berada di `../forms/`; SOP khusus §12, FORM-PTP-04 dan README menjadi indeks. Status seluruh form: **TELAH DITINJAU — BELUM DISETUJUI / BELUM BOLEH DIGUNAKAN SEBAGAI FORMULIR OPERASIONAL**.

## 6. Gate sebelum penerbitan
- [ ] Verifikasi visual PDF halaman 62–64.
- [ ] Konfirmasi item/terminologi dan data nameplate/OEM.
- [ ] Penetapan metode dan kriteria per tipe transmisi.
- [ ] Review SME mekanik dan listrik sesuai scope.
- [ ] Review JSA/LOTO dan validasi lapangan.
- [ ] Uji keterpakaian dan persetujuan formal document control.

**Kesimpulan:** tiga checklist tipe-spesifik telah direkonstruksi sebagai artefak terpisah. Ini bukan validasi teknis, legal approval, atau izin penggunaan operasional.
