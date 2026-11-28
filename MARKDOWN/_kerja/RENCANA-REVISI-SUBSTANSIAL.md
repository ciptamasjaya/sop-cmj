# Register Audit dan Perbaikan Substansial Dokumen SOP

> Dokumen kerja untuk mencatat audit, prioritas, keputusan, dan progres revisi Markdown agar pekerjaan berkelanjutan dan tidak hilang saat percakapan berakhir.
>
> **Status:** Audit awal  
> **Basis audit:** Markdown hasil konversi PDF pada `MARKDOWN/` (commit `c3b2ff7`)  
> **Prinsip:** Markdown saat ini diperlakukan sebagai transkripsi sumber, bukan otomatis sebagai SOP yang sudah tervalidasi. Revisi teknis harus diverifikasi terhadap peraturan, standar, manual alat, kompetensi personel, dan praktik keselamatan yang relevan.

## Dokumen yang masuk audit

| Dokumen | Prioritas awal | Status | Alasan / fokus audit |
|---|---|---|---|
| [SOP-BIDANG-PAA.md](../pesawat-angkat-dan-angkut/SOP-BIDANG-PAA.md) | P1 – tinggi | Belum direvisi | Ruang lingkup berbagai jenis PAA terlalu luas bila prosedur generik; perlu metode per jenis alat, pemeriksaan dokumen, inspeksi, pengujian, kriteria penerimaan, keselamatan, dan rekaman yang dapat dilaksanakan. |
| [SOP-BIDANG-PTP.md](../pesawat-tenaga-dan-produksi/source/SOP-BIDANG-PTP.md) | P1 – tinggi | Audit inventaris Tahap 13 dan rekonstruksi desk-review Batch 1–14 selesai; naskah SOP operasional hasil peninjauan tersedia di `MARKDOWN/pesawat-tenaga-dan-produksi/sop/`; verifikasi visual PDF dan validasi teknis masih outstanding | File sangat besar dan terdiri atas ITP, prosedur dan checklist berbagai mesin/jenis pekerjaan; perlu inventarisasi struktur, pemisahan/penataan materi, kriteria inspeksi dan pengujian, serta konsistensi. Jangan menghilangkan checklist teknis. |
| [SOP-BIDANG-PUBT.md](../pesawat-uap-dan-bejana-tekan/SOP-BIDANG-PUBT.md) | P1 – tinggi | Belum direvisi | SOP induk singkat dan petunjuk boiler/bejana/compressor serta ITP bercampur; perlu kejelasan alur proses, referensi dokumen terkendali, tanggung jawab, dan batas prosedur induk vs petunjuk spesifik. |
| [SOP-BIDANG-PENANGGULANGAN-KEBAKARAN.md](../proteksi-kebakaran/SOP-BIDANG-PENANGGULANGAN-KEBAKARAN.md) | P1 – tinggi | Belum direvisi | Prosedur hydrant/fire alarm perlu metode pemeriksaan terstruktur, parameter/kriteria, urutan pengujian, koordinasi dan pengamanan sistem, dokumentasi, serta tindak lanjut temuan. |
| [SOP-BIDANG-ELEVATOR-DAN-ESKALATOR.md](../elevator-dan-eskalator/SOP-BIDANG-ELEVATOR-DAN-ESKALATOR.md) | P1 – tinggi | Belum direvisi | Dokumen memuat dua prosedur dan lampiran/JSA; perlu kontrol keselamatan kerja yang rinci, urutan dan metode pengujian, kriteria hasil, koordinasi operator, pengamanan, serta pemeriksaan konsistensi JSA. |

## Temuan awal lintas dokumen

1. **Transkripsi bukan validasi:** penanda halaman dan isi PDF dipertahankan. Kesalahan OCR, ejaan, pengulangan, tabel yang kehilangan struktur, dan teks yang terpotong perlu dikoreksi dengan merujuk sumber PDF.
2. **Kriteria penerimaan belum konsisten atau belum eksplisit:** setiap metode pemeriksaan/pengujian perlu menyatakan dasar kriteria, metode, alat ukur, satuan, rekaman, dan penanganan hasil yang tidak memenuhi—sesuai jenis alat dan standar yang berlaku.
3. **Keselamatan kerja perlu menjadi bagian prosedur operasional:** analisis bahaya, izin kerja, isolasi energi/LOTO, pengamanan area, koordinasi pemilik/operator, batas kondisi aman, dan prosedur penghentian kerja harus disesuaikan dengan kegiatan sebenarnya.
4. **Pembagian dokumen perlu jelas:** SOP utama, petunjuk pelaksanaan, checklist, ITP, JSA, dan formulir laporan harus saling merujuk tanpa duplikasi atau kontradiksi.
5. **Kendali dokumen:** setiap revisi perlu mempertahankan identitas dokumen, revisi, persetujuan, rekam perubahan, serta penelusuran ke sumber.

## Urutan kerja

- [x] Tahap 1 — Audit awal dan draft substansial SOP induk PAA dibuat (integrasi dengan sumber/checklist dan validasi teknis per alat masih berlangsung).
- [ ] Tahap 2 — Audit mendalam PTP; inventarisasi konten dan checklist sebelum perubahan besar.
- [ ] Tahap 3 — Perbaikan PUBT dan penataan hubungan SOP induk dengan petunjuk boiler, bejana tekan, compressor.
- [ ] Tahap 4 — Perbaikan SOP Proteksi Kebakaran.
- [ ] Tahap 5 — Perbaikan SOP Elevator dan Eskalator.
- [ ] Tahap 6 — Review silang seluruh dokumen, referensi, terminologi, keselamatan, format, dan rekaman.
- [ ] Tahap 7 — Pembaruan register ini dengan status, commit, keputusan, dan item yang masih menunggu verifikasi.

## Catatan keselamatan dan validasi

- Revisi tidak boleh mengarang nilai batas, toleransi, faktor uji, tekanan, beban, interval, atau kriteria kelayakan. Nilai harus dapat ditelusuri ke sumber resmi, standar yang berlaku, spesifikasi pabrikan, atau dasar teknis yang disetujui.
- Jika sumber lama bertentangan dengan persyaratan terkini atau sumber teknis lain, catat isu tersebut dan lakukan verifikasi sebelum menetapkan teks pengganti.
- Revisi substansial adalah usulan untuk review dan persetujuan internal, bukan otomatis berlaku sebagai dokumen terkendali.
- Checklist dan lampiran operasional yang masih berguna harus dipertahankan atau direkonstruksi, bukan dibuang hanya demi merapikan dokumen.

## Log aktivitas

| Tanggal | Aktivitas | Status / referensi |
|---|---|---|
| 2026-11-28 | Audit awal lima file Markdown; dibuat register dan urutan perbaikan | Commit `da66e8d` di `main` |
| 2026-11-28 | Draft substansial SOP induk PAA dibuat | `MARKDOWN/pesawat-angkat-dan-angkut/REVISI-SOP-PAA.md`; commit `43913f6`; draft belum menggantikan sumber, perlu integrasi checklist dan validasi teknis per alat |
| 2026-11-28 | Draft instruksi teknis pemeriksaan/pengujian forklift disusun | `MARKDOWN/pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-FORKLIFT.md`; commit `8c94001`; parameter dan kriteria spesifik masih perlu validasi |
| 2026-11-28 | Draft instruksi teknis Overhead/Gantry Crane disusun | `MARKDOWN/pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-OVERHEAD-GANTRY-CRANE.md`; draft prosedur dan checklist 30 kelompok; commit `076db89`; parameter dan kriteria belum divalidasi |
| 2026-11-28 | Draft instruksi teknis Mobile Crane disusun | `MARKDOWN/pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-MOBILE-CRANE.md`; mencakup carrier, setup/stabilitas, outrigger/crawler, boom, counterweight, hoist, safety device, function/load test dan checklist; commit `b70df5d`; parameter dan kriteria perlu validasi |
| 2026-11-28 | Draft instruksi teknis Jib Crane disusun | `MARKDOWN/pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-JIB-CRANE.md`; mencakup support/anchorage, arm, pivot/slew, trolley/hoist, safety, measurement, NDT, test dan checklist; commit `3690eb1`; parameter perlu validasi |
| 2026-11-28 | Draft instruksi teknis Tower Crane disusun | `MARKDOWN/pesawat-angkat-dan-angkut/INSTRUKSI-TEKNIS-TOWER-CRANE.md`; mencakup foundation, mast, tie-in, climbing, jib/counter-jib, slew, trolley, hoist, safety, NDT, tests dan checklist; commit `1729f5e`; parameter perlu validasi |
| 2026-11-28 | Batch Lifting Equipment & Rigging: Shackle, Sling umum, Wire Rope Sling, Chain Sling, Webbing Sling, Spreader Bar dan Lifting Beam | 7 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; seluruh parameter/kriteria perlu review teknis dan validasi terhadap standar, manual serta regulasi |
| 2026-11-28 | Batch Rigging Accessories & Load Test Equipment: Master Link, Hook, Eye Bolt, Turnbuckle, Load Cell, Test Weight dan Water Bag | 7 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; draft parameter dan acceptance criteria memerlukan validasi sesuai standar, pabrikan dan test plan |

| 2026-11-28 | Batch Lifting Operation & Rigging Planning: lifting plan, sling angle/configuration, CoG, accessory selection, tandem lift, blind lift, signaling/communication dan exclusion zone | 8 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; kalkulasi, batas operasi dan kriteria harus direview dan diverifikasi sesuai regulasi, standar, pabrikan serta lift-specific plan |

| 2026-11-28 | Batch Load Handling, Transport & Storage: load handling, load securing/restraint, transport truck/trailer, storage accessories, crane components, lifting point/attachment dan irregular/fragile load | 7 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; kapasitas restraint, route/vehicle limits, attachment design dan kriteria perlu validasi teknis/engineering |

| 2026-11-28 | Batch Crane Structural Inspection & Mechanical Components: boom/jib, wire rope, sheaves, drum/anchorage, hook block, slewing mechanism, outrigger/support dan weld/NDT | 8 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; kriteria ukur, discard, acceptance NDT dan repair memerlukan OEM/standar/engineering basis |

| 2026-11-28 | Batch Crane Safety Devices, Controls & Functional Testing: LMI/LML, capacity limiter, A2B, limit switch, E-stop, brake, functional test dan warning/interlock | 8 draft instruksi teknis; test method, tolerances, limits dan release criteria perlu OEM dan technical validation |

| 2026-11-28 | Batch Crane Installation, Erection, Dismantling & Site Preparation: erection planning, mobile crane setup/ground, tower crane erection/dismantling, boom/jib assembly, counterweight, leveling, relocation/transport preparation dan commissioning/post-erection | 8 draft instruksi teknis di `MARKDOWN/pesawat-angkat-dan-angkut/`; setup, tolerances, load limits, sequence dan commissioning acceptance perlu validasi OEM/engineering/regulasi |

| 2026-11-28 | Batch Crane Maintenance, Repair & Preventive Maintenance: preventive maintenance, lubrication, hydraulic/electrical maintenance, repair/modification control, replacement parts, troubleshooting dan component history/records | 8 draft instruksi teknis; interval, lubricant, test values, adjustment, repair design dan acceptance perlu validasi OEM/engineering/standar/regulasi |

| 2026-11-28 | Batch Crane Electrical Systems & Controls: electrical inspection, motor, cable/conductor, grounding/protection, control/remote, VFD/drive, fault diagnosis dan electrical test/release | 8 draft instruksi teknis; isolation, test values, protection settings, acceptance criteria dan release memerlukan validasi OEM/standar/engineering |

| 2026-11-28 | Batch Crane Operation Safety & Operating Environment: safe operation, weather/wind, powerline hazard, pedestrian/traffic control, operator readiness, stop-work/abnormal conditions, shift handover dan parking/shutdown | 8 draft instruksi teknis; limit cuaca, jarak listrik, operational limits, emergency actions dan restart criteria wajib diverifikasi terhadap OEM, regulasi, risk assessment dan site procedures |

| 2026-11-28 | Batch Forklift Attachment, Configuration & Capacity Management: attachment inspection, changeover, sideshifter, fork positioner, clamp, rotator, capacity/configuration verification dan release | 8 draft instruksi teknis pada branch `docs/forklift-material-handling-batch-1`; kapasitas residual, test, repair acceptance dan konfigurasi wajib verifikasi OEM/engineering/regulasi/site risk assessment |


| 2026-11-28 | Batch Warehouse Truck & Material Handling: reach truck, reach truck operation, order picker, powered/manual pallet truck, battery charging, warehouse pedestrian traffic dan loading dock/ramp | 8 draft instruksi teknis di branch `docs/forklift-warehouse-truck-batch-2`; inspeksi, konfigurasi, grade/ramp, charging, traffic control dan emergency response harus divalidasi dengan OEM, regulasi dan risk assessment site |


| 2026-11-28 | Batch Forklift Safety Special: fork/mast inspection, load stability, pedestrian interaction, LPG refueling, emergency response dan slope operation | 6 draft instruksi teknis; acceptance criteria fork dan operasi ramp harus mengikuti OEM/regulasi, hindari parameter universal; emergency dan segregasi pedestrian dibahas terpisah |


| 2026-11-28 | Batch Telehandler dan Loader: inspeksi telehandler, operasi, verifikasi capacity chart, attachment/changeover, stabilizer/leveling dan loader inspection-operation | 6 draft instruksi teknis pada branch `docs/telehandler-loader-safety-batch-4`; kapasitas/chart, ground support, attachment compatibility dan acceptance perlu validasi OEM, standar, engineering dan risk assessment site |


| 2026-11-28 | Batch MEWP / platform elevasi: inspeksi pre-use, operasi aman, rescue/emergency lowering, ground setup, fall protection dan charging battery | 6 instruksi teknis pada branch `docs/mewp-platform-safety-batch-5`; diselaraskan dengan manual OEM, assessment site, rescue plan dan standar/regulasi relevan |


| 2026-11-28 | Batch MEWP special risks and lifecycle: trapping/crushing prevention, pedestrian control mode, familiarization/handover, loading/unloading/transport dan service/inspection/maintenance | 5 draft instruksi teknis pada branch `docs/mewp-special-risks-batch-6`; kontrol, prosedur, limits dan acceptance perlu review OEM, standar, regulasi dan site risk assessment |


| 2026-11-28 | Batch Material Hoist, Suspended Access Platform dan Winch: inspection/operation material hoist, suspended platform inspection/operation, winch inspection-operation | 5 draft instruksi teknis pada branch `docs/hoist-winch-suspended-platform-batch-7`; kelayakan, anchorage, capacity, test dan acceptance perlu validasi OEM, engineering, standar, regulasi dan site assessment |


| 2026-11-28 | Batch Special Lifting Devices: magnetic lifter, vacuum lifter, drum lifting/handling, pipe/tube lifting dan pengendalian personnel lifting dengan crane basket | 5 draft instruksi teknis pada branch `docs/special-lifting-devices-batch-8`; penggunaan dan kelayakan memerlukan validasi OEM, engineering, regulasi, izin dan risk assessment spesifik |


| 2026-11-28 | Batch Mounted Crane & Specialized Lifting: truck-mounted crane, excavator lifting (hanya unit yang diizinkan), container spreader, verifikasi load chart/configuration | 4 draft instruksi teknis di branch `docs-mounted-crane-excavator-lifting-batch-9`; kapasitas, konfigurasi dan kelayakan harus diverifikasi terhadap OEM, regulasi, engineering dan lift plan |


| 2026-11-28 | Batch Hoist & Winch Systems: wire rope hoist, chain hoist, winch brake/drum dan hoist limit/load protection | 4 instruksi teknis pada branch `docs-hoist-winch-suspended-load-batch-10`; overlap dengan batch terdahulu dibatasi melalui fokus pada pemeriksaan komponen dan proteksi sistem |


| 2026-11-28 | Batch Rail Crane & Travel Systems: monorail crane, RMG, crane rail/runway inspection dan travel/anti-collision/end-stop systems | 4 draft instruksi teknis di branch `docs-rail-monorail-crane-systems-batch-11`; tolerances, assessment structural, test method dan safety settings memerlukan basis OEM/engineering/standar/site-specific |

| 2026-11-28 | Batch 12 — audit gap cakupan dan konsistensi instruksi teknis PAA (desk-review) | `MARKDOWN/pesawat-angkat-dan-angkut/AUDIT-GAP-KONSISTENSI-PAA-BATCH-12.md` pada branch `docs-paa-final-gap-audit-batch-12`; drafting batch ditutup, SME/OEM/regulatory validation, field review dan approval masih outstanding |
| 2026-11-28 | Tahap 13 — inventarisasi awal PTP dan strategi penataan (desk-review) | `MARKDOWN/pesawat-tenaga-dan-produksi/docs/AUDIT-INVENTARIS-PENATAAN-PTP-TAHAP-13.md`; peta halaman sementara, checklist sumber dipertahankan, perlu verifikasi PDF sebelum rekonstruksi |