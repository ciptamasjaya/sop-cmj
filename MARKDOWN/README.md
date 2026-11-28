# SOP CMJ dalam Markdown

Konversi teks dari PDF di folder `SOP/`, dikelompokkan per bidang. Tiap file hasil konversi memuat penanda `<!-- Halaman N -->` sesuai halaman PDF asal, sehingga mudah ditelusuri kembali ke sumbernya.

## Sop bidang

| Bidang | Dokumen | Sumber | Halaman |
| --- | --- | --- | ---: |
| Elevator dan eskalator | [SOP BIDANG ELEVATOR DAN ESKALATOR.md](elevator-dan-eskalator/SOP%20BIDANG%20ELEVATOR%20DAN%20ESKALATOR.md) | `SOP/SOP BIDANG ELEVATOR DAN ESKALATOR.pdf` | 32 |
| Pesawat angkat dan angkut | [SOP BIDANG PAA.md](pesawat-angkat-dan-angkut/SOP%20BIDANG%20PAA.md) | `SOP/SOP BIDANG PAA.pdf` | 33 |
| Mesin perkakas dan produksi | [SOP BIDANG PTP.md](mesin-perkakas-dan-produksi/SOP%20BIDANG%20PTP.md) | `SOP/SOP BIDANG PTP.pdf` | 139 |
| Pesawat uap dan bejana tekan | [SOP BIDANG PUBT.md](pesawat-uap-dan-bejana-tekan/SOP%20BIDANG%20PUBT.md) | `SOP/SOP BIDANG PUBT.pdf` | 42 |
| Proteksi kebakaran | [SOP BIDANG PENANGGULANGAN KEBAKARAN.md](proteksi-kebakaran/SOP%20BIDANG%20PENANGGULANGAN%20KEBAKARAN.md) | `SOP/SOP BIDANG PENANGGULANGAN KEBAKARAN.pdf` | 66 |

## Instruksi teknis pesawat angkat dan angkut

- [Forklift](pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-FORKLIFT.md)
- [Overhead dan gantry crane](pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-OVERHEAD-GANTRY-CRANE.md)
- [Mobile crane](pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-MOBILE-CRANE.md)
- [Jib crane](pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-JIB-CRANE.md)
- [Tower crane](pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-TOWER-CRANE.md)

Draf revisi SOP bidang yang sama: [REVISI-SOP-PAA.md](pesawat-angkat-dan-angkut/REVISI-SOP-PAA.md).

## Dokumen kerja

- [RENCANA-REVISI-SUBSTANSIAL.md](_kerja/RENCANA-REVISI-SUBSTANSIAL.md) — register audit dan urutan perbaikan lintas bidang.

## Catatan

- Sumber konversi adalah folder `SOP/`, bukan `SOURCE/`. File `SOURCE/SOP BIDANG PENANGGULANGAN KEBAKARAN.pdf` terpotong dan tidak dapat dibaca; versi lengkap ada di `SOP/`.
- `MARKDOWN/mesin-perkakas-dan-produksi/SOP BIDANG PTP.md` berupa lampiran tabel/checklist riksa uji, jadi formatnya lebih menyerupai teks tabel daripada prosedur naratif.
- Judul bagian dan daftar poin sudah disesuaikan ke Markdown, tetapi isi kalimat tetap mengikuti PDF sumber, termasuk ejaan aslinya.
