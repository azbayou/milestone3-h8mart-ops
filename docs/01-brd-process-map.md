# 01 · BRD Ringkas + Process Map As-Is / To-Be · H8Mart Quick-Commerce Ops

**Nama:** Bayu Aziz

## 1. BRD Ringkas

| Item | Isi | Sumber |
| --- | --- | --- |
| Masalah bisnis (minimal 3, mencakup stok, SLA atau refund, dan reliability) | 1. **Stok mitra basi & sinkron gagal diam-diam:** H8Mart tidak memiliki gudang sendiri; seluruh `205` baris stok awal di `12` merchant (`core.merchant_stock`) tertinggal `6 jam` karena sinkronisasi dari Merchant Stock API sering terlambat atau gagal tanpa pemberitahuan (`M004` gagal HTTP `500` pada panggilan ganjil, `M009` gagal permanen `500`), memicu `152` order batal karena `stok_habis` dalam `90 hari` (termasuk lonjakan `8` dari `9` pembatalan di `M003` pada `hari_data_terakhir` `2026-11-27`, cancel rate toko `60,00%`).<br>2. **SLA pengantaran 30 menit terlewat & voucher manual:** Dari `11.715` pengantaran selesai (`core.deliveries`) selama `90 hari`, sebanyak `1.195` pengantaran (`10,20%`, sehingga capaian SLA 30 menit `89,80%`; bahkan turun ke `66,67%` pada `M012` dan `50,00%` pada `M003` di `2026-11-27`) melewati janji `30 menit`, sedangkan verifikasi telat dan penerbitan voucher masih dilakukan manual lewat spreadsheet.<br>3. **Refund order gagal manual & risiko bayar ganda:** Tercatat `822` order berstatus `cancelled`/`failed` dari `12.540` order `90 hari` (`cancel rate` `6,56%`). Tim Finance memproses refund manual tanpa `Idempotency-Key` maupun pemisahan ambang otomatis vs persetujuan berjenjang, sehingga berisiko membayar refund dua kali (*double refund*) atau mengembalikan dana order berstatus `unpaid` (`187` order `failed` dengan `payment_status = 'unpaid'`).<br>4. **CS kewalahan menarik data manual untuk pertanyaan merchant:** Mitra dari `12` toko di `3` zona (`Jakarta Selatan`, `Tangerang`, `Bekasi`) menanyakan penyebab order batal, KPI harian, dan sisa stok; staf CS harus menjalankan query lintas tabel satu per satu sehingga respons lambat.<br>5. **Ketiadaan pemantauan kegagalan & degradasi diam-diam:** Tidak ada alert maupun heartbeat ketika jadwal sinkronisasi stok atau laporan digest harian `07:00 WIB` berhenti, mengembalikan `0` baris (`200 OK` kosong), atau melambat drastis (`M007` dan gangguan jaringan). | [README.md](../README.md) Bagian 1 (*Skenario* butir 1–5), [seed/02-seed-data.sql](../seed/02-seed-data.sql) (`interval '6 hours'`), query SQL aktual PostgreSQL `core.merchant_stock`, `core.orders`, `core.deliveries`, `core.data_info`, serta [data-contract.md](../data-contract.md) Bagian 4. |
| Tujuan & ukuran keberhasilan (angka) | 1. Sinkronisasi stok otomatis setiap `15 menit` secara idempotent (`205` baris unik konsisten, `0` duplikat) dan validasi order real-time `< 2 detik` yang menolak stok kosong dengan HTTP `409`.<br>2. Pemrosesan `100%` voucher `delivery.late` dan refund `captured` bernilai `<= Rp100.000` secara otomatis dengan `0` kasus pembayaran ganda (`Idempotency-Key`), serta `100%` refund `> Rp100.000` melewati persetujuan manusia Tim Finance.<br>3. Penyelesaian otomatis pertanyaan operasional faktual merchant oleh Asisten AI `gpt-6-luna` berbasis MCP read-only (`confidence >= 0.75`) dengan `0` kebocoran lintas merchant dan `100%` pertanyaan di luar cakupan terekskalasi ke `ops.tickets`.<br>4. Deteksi gangguan produksi `< 1 menit` untuk error eksplisit/diam-diam/perlambatan `> 10.000 ms` ke grup Telegram Ops dan `< 20 menit` pada monitor heartbeat Push Uptime Kuma. | [README.md](../README.md) Bagian 1 (*Hasil akhir yang harus bisa ditunjukkan*), [guide/wf1-stock-sync-order-intake.md](../guide/wf1-stock-sync-order-intake.md) s.d. [guide/wf5-reliability-monitoring.md](../guide/wf5-reliability-monitoring.md), dan target SLA operasional (Bagian 6). |
| Stakeholder & actor | **Internal H8Mart:** Tim Ops (pemantau sinkron stok, digest pagi, alert error/lambat, dead-letter), Tim Finance (approver refund `> Rp100.000` di Telegram), Tim CS (penangan tiket eskalasi merchant `ops.tickets`).<br>**Eksternal:** `12` Mitra Merchant (`M001`–`M012` di Jakarta Selatan, Tangerang, Bekasi), `800` Pelanggan, `6` Kurir Mitra.<br>**Sistem/Aktor Teknis:** n8n `2.44.7`, PostgreSQL `h8mart` (`mcp_reader`, `ops_writer`), Merchant Stock API, Payment API, Notification API, Uptime Kuma, OpenAI `gpt-6-luna`, Bot Telegram H8Mart Assistant. | [README.md](../README.md) Bagian 1 & 3, [data-contract.md](../data-contract.md) Bagian 1–4, query tabel master `core.*`, dan [guide/telegram-bot.md](../guide/telegram-bot.md). |
| Volume & frekuensi | • **Order historis (90 hari):** `12.540` order (`139,33` order/hari; `±4.180` order/bulan ekuivalen 30 hari), rata-rata nilai order `Rp110.950`.<br>• **Sinkronisasi stok (WF1 Jalur A):** setiap `15 menit` (`96` run/hari = `2.880` run/bulan; `12` panggilan API merchant/run = `1.152` request/hari).<br>• **Digest pagi (WF1 Jalur C):** `1 kali/hari` pukul `07:00 WIB` (`30` run/bulan).<br>• **Event transaksi (WF1 Jalur B & WF4):** real-time via webhook (`order.created` `±4.180`/bulan, `delivery.late` `±398` kasus/bulan, `order.failed`/`cancelled` `274` evaluasi/bulan).<br>• **Tanya-jawab merchant (WF3):** on-demand via Webhook & Telegram (asumsi operasional `2` pertanyaan/merchant/hari = `720` pertanyaan/bulan, dirinci di Bagian 6). | Query SQL `core.orders` & `core.deliveries`, jadwal operasional di [README.md](../README.md) Bagian 1, serta asumsi frekuensi chat di Bagian 6. |
| Aturan bisnis BR1 | **Validasi Stok & Idempotensi Order Masuk (`D1`):** Event `order.created` wajib valid (`items.length > 0`, `qty > 0`; bila tidak valid ditolak HTTP `422`). Terhadap `core.merchant_stock`: bila ada item `tersedia < diminta` -> ditolak HTTP `409` (`stok_habis`); bila cukup dengan sisa estimasi `1–3` unit -> diterima HTTP `200` disertai peringatan `stok_menipis` ke `merchant-ops`; bila sisa `> 3` unit -> diterima HTTP `200` normal. `order_id` duplikat wajib dijawab idempotent tanpa membuat baris ganda. | [guide/wf1-stock-sync-order-intake.md](../guide/wf1-stock-sync-order-intake.md), [fixtures/event-order-created-ok.json](../fixtures/event-order-created-ok.json) & varian fixture order, serta kebijakan `D1`. |
| Aturan bisnis BR2 | **Kompensasi Keterlambatan & Refund Berjenjang (`D3`):** Event `delivery.late` menerima voucher otomatis sekali bayar (`Idempotency-Key: voucher-<order_id>`): telat `1–15` menit = `Rp10.000`, `16–30` menit = `Rp20.000`, `> 30` menit = `Rp30.000`. Event `order.failed` hanya direfund jika `payment_status = 'captured'` (order `'unpaid'` diabaikan tanpa panggil Payment) sebesar `core.orders.total_amount` (`Idempotency-Key: refund-<order_id>`): `<= Rp100.000` otomatis (`approved_by = 'auto'`), sedangkan `> Rp100.000` wajib menunggu persetujuan **Approve/Decline** Tim Finance di grup Telegram Finance. | [data-contract.md](../data-contract.md) Bagian 2 & 4.2, [guide/wf4-compensation-refund.md](../guide/wf4-compensation-refund.md), dan [fixtures/event-order-failed-besar.json](../fixtures/event-order-failed-besar.json) & varian. |
| Aturan bisnis BR3 | **Tata Kelola AI, Isolasi Merchant & Ketahanan Sistem (`D2`, `D4`, `D5`):** (a) Seluruh acuan "kemarin"/"hari ini" di digest dan AI wajib memakai `core.data_info.hari_data_terakhir` (`2026-11-27` pada seed); (b) WF3 hanya membaca DB lewat MCP Server WF2 (`mcp_reader` read-only), mengikat `merchant_id` dari payload sistem atau allowlist `ops.telegram_merchants` (bukan dari teks bebas), dan membungkus `customer_note` sebagai data tak tepercaya; (c) Jawaban AI hanya dikirim bila lolos guardrail deterministik (`confidence >= 0.75`, `perlu_eskalasi = false`, bebas frasa janji kompensasi); bila gagal atau LLM error wajib membuat tiket `ops.tickets` + alert grup CS; (d) Kegagalan API di-retry `3×`, kegagalan permanen masuk `ops.dead_letter` + alert WF5 ke grup Ops, sinkron `0` baris atau digest `0` order digagalkan sebelum heartbeat Uptime Kuma, dan durasi sinkron `> 10.000 ms` memicu alert pelambatan. | [data-contract.md](../data-contract.md) Bagian 1–5, [guide/wf2-merchant-data-tools.md](../guide/wf2-merchant-data-tools.md), [guide/wf3-ai-merchant-assistant.md](../guide/wf3-ai-merchant-assistant.md), [guide/wf5-reliability-monitoring.md](../guide/wf5-reliability-monitoring.md), dan [fixtures/dev-set-asisten.json](../fixtures/dev-set-asisten.json). |
| Dalam scope automasi | Lima workflow terpadu n8n `2.44.7` self-hosted: **WF1** (Sinkron Stok 15m, Webhook Order Intake, Digest 07:00 WIB), **WF2** (MCP Server 3 Postgres Tool read-only), **WF3** (Asisten AI Merchant terpadu untuk Webhook & Telegram Trigger ber-allowlist + Guardrail CS), **WF4** (Voucher Otomatis & Refund Berjenjang dengan Approval Telegram Finance), dan **WF5** (Error Workflow Pusat, Alert Ops, & Jejak Notifikasi) di atas VPS HTTPS (Docker Compose + Caddy + DuckDNS). | [README.md](../README.md) Bagian 3, [guide/tasks.md](../guide/tasks.md), dan [workflows/README.md](../workflows/README.md). |
| Di luar scope (saat ini) | Pengelolaan gudang/rak fisik mitra merchant, aplikasi mobile pelanggan/kurir, algoritma dispatch kurir, negosiasi kompensasi khusus di luar tier baku, perubahan harga/katalog produk oleh AI, rekonsiliasi akuntansi buku besar bank, integrasi WhatsApp Business, serta eksekusi *replay* otomatis `ops.dead_letter` tanpa verifikasi operator. | [README.md](../README.md) Bagian 1 & 3, serta batas read-only di [guide/wf3-ai-merchant-assistant.md](../guide/wf3-ai-merchant-assistant.md). |

## 2. Process Map As-Is (proses manual hari ini)

Proses operasional saat ini bergantung pada penarikan data berkala secara manual, pemeriksaan spreadsheet terpisah antar tim Ops, Finance, dan CS, serta tidak adanya mekanisme deteksi dini ketika sinkronisasi stok atau laporan pagi gagal diam-diam. Akibatnya, jeda waktu terjadi pada setiap serah terima antar tim dan kesalahan seperti pembatalan stok habis, keterlambatan kompensasi, hingga *double refund* baru diketahui setelah keluhan masuk.

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    START(["START: Operasional Harian H8Mart (12 Merchant)"]) --> P1["P1: Staf Ops menarik stok mitra manual berkala (data tertinggal/basi hingga 6 jam)"]
    P1 -. "Script/API mitra gagal tanpa notifikasi" .-> EX_A1["EX1: Kegagalan diam-diam stok dan laporan tidak disadari Tim Ops"]
    P1 --> P2["P2: Pelanggan checkout order di aplikasi berdasarkan data stok lama"]
    P2 --> DM1{"DM1: Barang fisik benar-benar tersedia di toko mitra?"}
    DM1 -. "Tidak (habis di rak)" .-> EX_A2["EX2: Order terpaksa batal pasca-bayar (stok_habis) dan keluhan pelanggan"]
    DM1 -- "Ya" --> P3["P3: Mitra menyiapkan pesanan dan kurir mengantar (target SLA 30 menit)"]
    P3 --> DM2{"DM2: Pengantaran lewat 30 menit atau order gagal terkirim?"}
    DM2 -- "Tepat waktu" --> P6["P6: Staf Ops merekap laporan KPI harian pagi secara manual dari database"]
    DM2 -- "Telat > 30 menit" --> P4["P4: Staf Ops merekap keterlambatan di spreadsheet dan hitung voucher manual"]
    DM2 -- "Order gagal / batal bayar" --> P5["P5: Staf Finance cek mutasi manual dan input refund satu per satu ke gateway"]
    EX_A2 --> P5
    P5 --> DM3{"DM3: Rekap spreadsheet Finance mutakhir dan bebas duplikasi?"}
    DM3 -. "Tidak (jeda update manual)" .-> EX_A3["EX3: Refund terbayar dua kali (double refund) atau salah nominal"]
    DM3 -- "Ya" --> P7["P7: Staf CS menarik query SQL manual tiap kali merchant tanya alasan batal/KPI"]
    P4 --> P7
    EX_A1 --> P7
    EX_A3 --> P7
    P7 --> P6
    P6 --> END(["END: Operasional reaktif, lambat, rawan selisih biaya, dan tanpa visibilitas"])
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class START,END orange
    class P1,P2,P3,P4,P5,P6,P7,DM1,DM2,DM3 navy
    class EX_A1,EX_A2,EX_A3 opt
```

## 3. Process Map To-Be (rancangan automasi)

Pada rancangan To-Be, seluruh proses berulang dan deterministik dijalankan otomatis oleh lima workflow n8n (`WF1`–`WF5`) secara idempotent, sementara titik keputusan berbasis konteks bahasa alami ditangani oleh AI Agent (`WF3` + MCP `WF2`) yang dibatasi guardrail deterministik, dan titik berisiko finansial tinggi atau eskalasi tetap melibatkan manusia (`H1` Tim Finance, `H2` Tim CS).

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    subgraph SINKRON_DIGEST["WF1 Jalur A dan C: Sinkronisasi Stok dan Digest Harian"]
      T1(["T1: Schedule 15 Menit dan 07:00 WIB"]) --> P1["P1: Loop 12 Merchant + Retry 3x, Normalisasi dan Merge Katalog, Hitung KPI"]
      P1 --> D2{"D2: Anomali 0 Baris / 0 Order, Durasi > 10s, atau Stok Habis Baru?"}
      D2 -- "Normal / Stok Habis Baru" --> P2["P2: Upsert Idempotent core.merchant_stock, Catat ops.sync_runs, Push Kuma dan Digest Ops (via MCP WF2)"]
    end

    subgraph ORDER_MASUK["WF1 Jalur B: Validasi Order Real-Time"]
      T2(["T2: Webhook POST /webhook/h8mart-order"]) --> D1{"D1: Payload Valid dan Stok Cukup (Habis / Tipis 1-3 / Cukup > 3)?"}
      D1 -- "Cukup (>3) / Tipis (1-3)" --> P3["P3: Simpan Idempotent core.orders + Respond 200 (beserta peringatan stok_menipis)"]
      D1 -- "Stok Habis / Invalid" --> P4["P4: Tolak Sinkron Respond 409 stok_habis atau 422 Invalid"]
    end

    subgraph KOMPENSASI_REFUND["WF4: Kompensasi SLA dan Refund Berjenjang"]
      T3(["T3: Webhook POST /webhook/h8mart-events"]) --> D3{"D3: Voucher Telat (10rb/20rb/30rb) atau Refund Captured <= 100rb vs > 100rb?"}
      D3 -- "Voucher / Refund <= Rp100rb" --> P5["P5: Panggil Payment API (Idempotency-Key + Retry 3x), Update ops.* dan Notifikasi"]
      D3 -- "Refund > Rp100rb" --> H1[/"H1: Manusia Tim Finance Approve/Decline via Telegram Grup Finance"/]
      H1 -- "Approve" --> P5
      H1 -- "Decline" --> P6["P6: Update ops.refund_actions status=rejected (Payment Tidak Dipanggil)"]
    end

    subgraph ASISTEN_MERCHANT["WF3 + WF2: Asisten AI Merchant, Telegram Allowlist dan Guardrail"]
      T4(["T4: Webhook /webhook/h8mart-assistant dan Telegram Trigger Allowlist WF3"]) --> AI1["AI1: D4 Analisis AI Agent gpt-6-luna + MCP Client Tool Read-Only WF2 (mcp_reader)"]
      AI1 --> D5{"D5: Lolos Guardrail Deterministik (conf >= 0.75, non-eskalasi, aman injeksi)?"}
      D5 -- "Ya (Lolos)" --> P7["P7: Kirim Jawaban Terstruktur status=dijawab ke Merchant"]
      D5 -- "Tidak / Error LLM" --> P8["P8: Fallback dan INSERT ops.tickets + Alert Grup Telegram Tim CS"]
      P8 --> H2[/"H2: Manusia Tim CS Menindaklanjuti Tiket Eskalasi Merchant"/]
    end

    P1 -. "M009 Gagal 3x" .-> EX1["EX1: Catat ops.dead_letter (business_key) dan Lanjutkan Merchant Lain"]
    D2 -. "0 Baris / 0 Order / >10s" .-> EX2["EX2: Stop and Error -> WF5 Error Workflow Alert Grup Ops dan Kuma Down"]
    P5 -. "Payment Down 3x (HM-SP-099)" .-> EX1
    EX1 -.-> EX2
    P2 & P3 & P4 & P6 & P7 & H2 --> END(["END: Operasional Terotomasi, Idempotent, Terpantau, dan Terkendali"])

    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class T1,T2,T3,T4,H1,H2,END orange
    class P1,P2,P3,P4,P5,P6,P7,P8,D1,D2,D3,AI1,D5 navy
    class EX1,EX2 opt
    style SINKRON_DIGEST fill:none,stroke:#1C4587,stroke-width:2px
    style ORDER_MASUK fill:none,stroke:#F06634,stroke-width:2px
    style KOMPENSASI_REFUND fill:none,stroke:#1C4587,stroke-width:2px
    style ASISTEN_MERCHANT fill:none,stroke:#F06634,stroke-width:2px
```

## 4. Tabel Translasi ke Automation Flow

| Kode | Langkah manual (as-is) | Elemen automation flow (n8n) | Nama node / workflow | Alasan (bukan sekadar mengulang nama node) |
| --- | --- | --- | --- | --- |
| `T1` | Staf Ops memulai penarikan stok dan rekap laporan pagi secara manual | Pemicu terjadwal otomatis tiap 15 menit dan pukul 07:00 WIB zona `Asia/Jakarta` | `WF1 - Stock Sync & Order Intake` -> `Jadwal Sinkron 15 Menit`, `Jadwal Digest 07.00 WIB` | Menjaga jeda kesegaran stok maksimal 15 menit (turun dari 6 jam) dan menjamin digest pagi selalu terkirim konsisten sebelum jam operasional puncak tanpa intervensi operator. |
| `P1` | Staf Ops menarik stok API satu per satu dan mencocokkan SKU manual | Iterasi sekuensial per merchant (`batchSize: 1`) + retry 3×, normalisasi tipe/kapitalisasi, merge katalog, dan agregasi KPI | `WF1 - Stock Sync & Order Intake` -> `Loop Per Merchant`, `Ambil Stok Merchan API`, `Normalisasi Stok`, `Gabungkan Katalog`, `Hitung KPI Harian` | Di n8n, `Retry On Fail` mengevaluasi keberhasilan dari item pertama sehingga `batchSize: 1` wajib agar retry `M004` berjalan per toko; normalisasi `sku` ke huruf besar dan `qty` ke integer mencegah gagal join relasional dengan `core.products`. |
| `D2` | Kegagalan diam-diam stok/laporan baru disadari setelah keluhan masuk | Gerbang deterministik `0` baris stok, `0` order digest, durasi `> 10.000 ms`, dan komparasi stok baru habis (`qty_lama > 0 -> 0`) | `WF1 - Stock Sync & Order Intake` -> `Ada baris stok?`, `Digest Kosong?`, `Terlalu Lambat?`, `Ada Produk Habis Baru?` | Mencegah *silent failure* ketika API merespons HTTP `200 OK` dengan `items: []` atau digest kosong: eksekusi langsung dihentikan via `Stop and Error` **sebelum** ping heartbeat sehingga monitor Uptime Kuma tidak tertipu tetap hijau. |
| `P2` | Staf Ops menginput stok terbaru dan mengirim rekap pagi ke grup | Upsert idempotent ber-PK komposit `(merchant_id, product_id)`, pencatatan metrik run, heartbeat Kuma, dan digest via MCP WF2 | `WF1 - Stock Sync & Order Intake` -> `Upsert Stok`, `Catat Sync Run`, `Heartbeat Uptime Kuma`, `Alasan Batal Teratas`, `Kirim Digest Telegram` | `ON CONFLICT DO UPDATE` menjaga tabel tetap `205` baris bebas duplikat pada pengulangan 15 menit; pemanggilan `Alasan Batal Teratas` memakai MCP WF2 menjamin rumus KPI & breakdown alasan batal seragam dengan Asisten AI. |
| `T2` | Order masuk langsung ke aplikasi tanpa verifikasi stok real-time yang akurat | Webhook sinkron berautentikasi Header Auth `X-H8Mart-Token` | `WF1 - Stock Sync & Order Intake` -> `Webhook Order Masuk` | Melindungi endpoint transaksi dari panggilan tidak terotorisasi sebelum menyentuh logika bisnis dan menjamin respons sinkron dalam satu siklus HTTP checkout. |
| `D1` | Pelanggan mendapati barang kosong setelah pembayaran diproses | Validasi skema payload (`422`), cek idempotensi `order_id`, dan percabangan 3 arah ketersediaan stok (`habis` / `menipis` / `cukup`) | `WF1 - Stock Sync & Order Intake` -> `Validasi Payload Order`, `Event Order Valid?`, `Cek Idempotensi & Stok Order`, `Routing Stok Order` | Mengeliminasi *race condition* dan pembatalan pasca-bayar secara deterministik tanpa biaya/latensi AI: duplikat `order_id` dibalas idempotent tanpa baris ganda, stok kurang langsung ditolak `409`, dan sisa `1–3` unit memberi sinyal dini. |
| `P3` | Order dicatat manual atau diproses tanpa peringatan stok menipis | Penyimpanan order idempotent, alert `merchant-ops` bila sisa `1–3` unit, dan balasan HTTP `200` | `WF1 - Stock Sync & Order Intake` -> `Catat Order`, `Perlu Peringatan Stok Tipis?`, `Kirim Peringatan Stok Tipis`, `Respon 200 Stok Menipis`, `Respon 200 Diterima` | Memisahkan pengiriman notifikasi operasional asinkron dari pencatatan transaksi inti sehingga mitra segera mengisi ulang rak kritis tanpa menghambat konfirmasi checkout. |
| `P4` | Order bermasalah baru dibatalkan belakangan oleh toko/CS | Penolakan HTTP sinkron (`422` payload invalid / `409` `stok_habis`) tanpa menulis ke `core.orders` | `WF1 - Stock Sync & Order Intake` -> `Respon 422 Payload Tidak Valid`, `Respon 409 Stok Habis` | Menjaga integritas basis data operasional agar hanya pesanan dengan stok tervalidasi yang masuk ke `core.orders`, sekaligus memberi informasi SKU dan sisa stok yang tepat kepada pemanggil. |
| `T3` | Tim Ops & Finance memantau keterlambatan dan order gagal dari spreadsheet harian | Webhook event `delivery.late` & `order.failed` berautentikasi Header Auth `X-H8Mart-Token` | `WF4 · Kompensasi dan Refund` -> `Webhook Event Masuk`, `Validasi Awal Payload`, `Payload Event Valid?` | Mengubah pemrosesan kompensasi dari batch manual harian menjadi *event-driven* real-time dengan validasi awal sehingga payload cacat langsung tertolak `422` sebelum menyentuh tabel keuangan. |
| `D3` | Staf Ops/Finance menghitung tier voucher, cek status bayar, dan menilai kelayakan refund secara manual | Evaluasi aturan kebijakan `D3` (`payment_status = 'captured'`, tier voucher `10rb/20rb/30rb`, ambang refund `<= Rp100.000` vs `> Rp100.000`) & gerbang idempotensi | `WF4 · Kompensasi dan Refund` -> `Ambil Data Order`, `Tentukan Kebijakan D3`, `Routing Kebijakan D3`, `Perlu Approval Finance?` | Mencegah kebocoran dana akibat refund pada order `unpaid` dan menegakkan pemisahan risiko finansial: klaim kecil/terstandar diproses otomatis tanpa antrean, sedangkan klaim besar ditahan untuk kendali manusia. |
| `H1` | Tim Finance memeriksa email/chat manual untuk menyetujui refund bernilai besar | Interaksi persetujuan manusia dua tombol (*Approve/Decline*) langsung di grup Telegram Finance | `WF4 · Kompensasi dan Refund` -> `Respon 202 Menunggu Approval`, `Minta Approval Finance`, `Disetujui Finance?` | Menjaga akuntabilitas manusia (*segregation of duties*) untuk refund `> Rp100.000` tanpa memaksa webhook pemanggil menunggu lama (`202` segera dikembalikan lebih dulu) dan menghindari error parsing Markdown Telegram. |
| `P5` | Staf Finance/Ops mengeksekusi voucher atau transfer refund satu per satu di portal pembayaran | Pencatatan status idempotent DB, panggilan Payment API dengan `Idempotency-Key` + retry `3×`, dan notifikasi pelanggan | `WF4 · Kompensasi dan Refund` -> `Catat Voucher Idempotent`, `Panggil Payment Voucher`, `Catat Usulan Refund Idempotent`, `Panggil Payment Refund`, `Notifikasi Pelanggan Refund` | Penyematan `Idempotency-Key` sejak percobaan pertama menjamin retry jaringan maupun webhook ganda tidak pernah menimbulkan *double voucher* atau *double refund* di Payment Gateway. |
| `P6` | Penolakan klaim refund tidak tercatat rapi atau tetap berisiko terbayar ulang | Pembaruan status akhir `rejected` pada `ops.refund_actions` + jejak audit ke `/notify` tanpa memanggil Payment API | `WF4 · Kompensasi dan Refund` -> `Tandai Refund Ditolak`, `Notifikasi Refund Ditolak` | Memastikan keputusan penolakan Finance bersifat final dan idempotent: jika webhook `order_id` yang sama dikirim ulang, gerbang idempotensi langsung berhenti tanpa mengirim ulang permintaan approval atau mencairkan dana. |
| `T4` | Merchant menghubungi CS lewat chat/email dan menunggu antrean balasan | Dua pintu masuk dalam satu workflow WF3 (Webhook API & Telegram Trigger ber-allowlist `ops.telegram_merchants`) | `WF3 · Asisten AI Merchant` -> `Terima Pertanyaan Webhook`, `Terima Pesan Telegram`, `Cek Allowlist Merchant`, `Chat Terdaftar?`, `Ambil Hari Data Terakhir` | Menyatukan logika AI, guardrail, dan eskalasi dalam satu alur terpusat sementara identitas `merchant_id` dikunci di hulu (payload sistem / allowlist DB) agar mitra tidak dapat melakukan *spoofing* akun toko lain lewat prompt. |
| `AI1` (`D4`) | Staf CS membaca pertanyaan merchant, mencari data di beberapa tabel SQL, lalu merangkai penjelasan manual | Agen AI `gpt-6-luna` terhubung ke 3 tool Postgres read-only via MCP Server WF2 (`mcp_reader`) dengan `Structured Output Parser` | `WF3 · Asisten AI Merchant` -> `Asisten Merchant`, `Model Chat gpt-6-luna`, `Tool Data Merchant MCP WF2`, `Parser Output Terstruktur`; `WF2 · Merchant Data Tools (MCP Server)` -> `MCP Server H8Mart Tools`, `get_merchant_daily_kpi`, `get_merchant_cancel_reasons`, `get_merchant_stock_status` | Memisahkan penalaran bahasa alami (`WF3`) dari akses database (`WF2`) sesuai prinsip *least-privilege*: agen hanya dapat mengeksekusi query read-only terparameter untuk `merchant_id` pemohon dan dilarang menulis langsung ke database. |
| `D5` | Staf CS meninjau sendiri apakah jawaban aman dan tidak menjanjikan kompensasi di luar aturan | Evaluasi guardrail kode deterministik pasca-AI (`confidence >= 0.75`, `perlu_eskalasi == false`, bebas frasa janji kompensasi & kebocoran ID lain) | `WF3 · Asisten AI Merchant` -> `Evaluasi Guardrail`, `Lolos Guardrail?` | Keamanan tidak boleh bergantung pada penilaian LLM atas dirinya sendiri: kode deterministik memblokir halusinasi, klaim kompensasi akibat *prompt injection* `customer_note`, serta permintaan prediksi/aksi tulis sebelum pesan keluar. |
| `P7` | Staf CS mengetik balasan manual setelah menarik query SQL | Pengiriman balasan terstruktur `status: "dijawab"` ke pemanggil Webhook atau chat pribadi Telegram mitra | `WF3 · Asisten AI Merchant` -> `Sumber Balasan Dijawab?`, `Balas Dijawab`, `Kirim Jawaban Telegram` | Memangkas waktu jawab pertanyaan faktual dari hitungan menit menjadi detik dengan format konsisten yang merujuk tepat pada `hari_data_terakhir` (`2026-11-27`) dan metrik aktual MCP. |
| `P8` & `H2` | Pertanyaan rumit atau saat sistem bermasalah tertahan di chat tanpa nomor tiket | Fallback error LLM (`On Error: Continue`) + pembuatan tiket `ops.tickets`, notifikasi grup Telegram CS, dan tindak lanjut manusia | `WF3 · Asisten AI Merchant` -> `Fallback: AI Gagal`, `Buat Tiket CS`, `Kabari Grup CS Telegram`, `Catat Jejak Notifikasi CS`, `Balas Eskalasi`, `Kirim Eskalasi Telegram` | Menjamin kegagalan API LLM (`429`/`401`/timeout) maupun kasus di luar wewenang AI tidak pernah menghasilkan HTTP `500` atau jawaban ngawur, melainkan turun mulus (*graceful degradation*) menjadi tiket ber-ID jelas bagi Tim CS. |
| `EX1` | Kegagalan API mitra/gateway hilang tanpa jejak atau memblokir proses batch lain | Pencatatan payload gagal beserta `business_key` ke `ops.dead_letter` dan penyambungan kembali ke loop merchant | `WF1 - Stock Sync & Order Intake` -> `Catat Dead-Letter Stok`, `Alert Merchant Gagal`, `Alert Merchant Gagal via Telegram`; `WF4 · Kompensasi dan Refund` -> `Update Voucher Failed & Dead-Letter`, `Tandai Refund Gagal & Catat Dead-Letter` | Mengisolasi kegagalan permanen (`M009`, `HM-SP-099`) agar tidak memutus sinkronisasi 11 merchant lain di loop WF1 dan menyimpan konteks transaksi lengkap di PostgreSQL untuk investigasi serta *replay* terkendali. |
| `EX2` | Gangguan alur baru diketahui setelah keluhan menumpuk | Penghentian alur terkendali (`Stop and Error`) yang ditangkap terpusat oleh Error Workflow WF5 untuk mengirim alert ke grup Ops | `WF1 - Stock Sync & Order Intake` -> `Gagal: Sinkron 0 Baris`, `Gagal: Digest Kosong`; `WF4 · Kompensasi dan Refund` -> `Gagal: Payment`, `Gagal: Payment Voucher`; `WF5 · Error Workflow dan Monitoring` -> `Tangkap Error Workflow`, `Susun Konteks Alert Ops`, `Kirim Alert Telegram Ops`, `Catat Jejak Alert Notification API` | Mengonsolidasikan seluruh error lintas workflow ke satu titik notifikasi ber-*business key* dan tautan eksekusi n8n (`Parse Mode: HTML` tersanitasi) sehingga Tim Ops langsung mengetahui workflow, node, dan konteks kejadian dalam `< 1 menit`. |

## 5. Langkah yang Sengaja Tidak Diautomasi

| Langkah | Kenapa tetap manusia | Bentuknya di workflow |
| --- | --- | --- |
| Persetujuan (*Approval*) refund bernilai besar (`> Rp100.000`) oleh Tim Finance | Berdampak langsung pada arus kas keluar H8Mart dan rawan penyalahgunaan atau anomali klaim bernilai tinggi sehingga memerlukan akuntabilitas penilaian manusia (*segregation of duties*). | Di `WF4 · Kompensasi dan Refund`, node `Perlu Approval Finance?` mengarahkan nominal `> Rp100.000` ke `Minta Approval Finance` (`Send and Wait for Response` ke grup Telegram Finance) sambil menahan status `pending_approval` di `ops.refund_actions` hingga tombol **Approve** atau **Decline** diketuk. |
| Penanganan negosiasi kompensasi khusus, permintaan ubah harga/katalog, dan tiket eskalasi oleh Tim CS | Kebijakan kompensasi di luar tier baku, perubahan master harga/stok, serta pertanyaan prediktif/kompleks membutuhkan otorisasi tulis, empati layanan, dan pertimbangan komersial yang sengaja tidak diberikan ke asisten AI read-only. | Di `WF3 · Asisten AI Merchant`, `Evaluasi Guardrail` dan `Fallback: AI Gagal` mengarahkan kasus tersebut ke `Buat Tiket CS` (`INSERT INTO ops.tickets status='open'`), mengirim detail `#ticket_id` lewat `Kabari Grup CS Telegram`, dan membalas mitra `status: "eskalasi_cs"`. |
| Investigasi insiden vendor eksternal permanen dan keputusan *replay* / *discard* `ops.dead_letter` oleh Tim Ops | Kegagalan yang tetap bertahan setelah 3× retry otomatis (seperti endpoint POS `M009` `500` atau gateway Payment `503` pada `HM-SP-099`) menandakan insiden sistem mitra yang memerlukan koordinasi vendor lebih dulu; me-*replay* otomatis tanpa perbaikan akar masalah hanya memicu banjir kegagalan berulang. | Di `WF1` dan `WF4`, kegagalan permanen dicatat ke `ops.dead_letter` (`status = 'open'`) disertai `business_key`, lalu `WF5 · Error Workflow dan Monitoring` mengirim alert ber-tautan eksekusi lewat `Kirim Alert Telegram Ops` agar operator menindaklanjuti manual. |
| Manajemen allowlist akun Telegram mitra (`ops.telegram_merchants`), rotasi kredensial, dan kalibrasi ambang kebijakan | Pemetaan `chat_id` pribadi ke `merchant_id`, penetapan ambang `stok_menipis` (`1–3`) atau batas refund (`Rp100.000`), serta rotasi secret menyangkut kontrol akses identitas dan tata kelola keamanan yang tidak boleh dibuka via registrasi mandiri oleh AI/webhook publik. | `WF3 · Asisten AI Merchant` hanya membaca tabel `ops.telegram_merchants` melalui `Cek Allowlist Merchant` (`mcp_reader` read-only) dan menolak pesan `chat_id` tak terdaftar melalui `Balas Chat Asing Ditolak Sopan`; pemeliharaan allowlist dilakukan admin lewat jalur PostgreSQL terotorisasi. |

## 6. Asumsi & pertanyaan terbuka

- **Asumsi eksplisit:**
  1. **Konversi volume bulanan (30 hari):** Volume bulanan dihitung proporsional langsung dari dataset historis 90 hari (`volume_90_hari ÷ 3`): `12.540 ÷ 3 = 4.180` order/bulan, `1.195 ÷ 3 ≈ 398` kasus keterlambatan `> 30 menit`/bulan, dan `822 ÷ 3 = 274` order batal/gagal/bulan (`145` bernilai `<= Rp100.000` dan `129` bernilai `> Rp100.000`).
  2. **Tanggal acuan "kemarin" / "hari ini":** Seluruh digest pagi (`WF1` Jalur C), tool MCP (`WF2`), dan Asisten AI (`WF3`) mengacu ke `core.data_info.hari_data_terakhir` (`2026-11-27`) agar konsisten dan deterministik terhadap dataset 90 hari, sedangkan order masuk real-time (`WF1` Jalur B) mencatat timestamp aktual zona `Asia/Jakarta`.
  3. **Frekuensi tanya-jawab merchant:** Karena tabel `ops.tickets` pada seed awal masih kosong, beban interaksi Asisten AI diasumsikan rata-rata `2 pertanyaan/merchant/hari` pada `12` merchant aktif = `720 pertanyaan/bulan` (`30` hari), dengan proporsi selesai otomatis `60%` (`432` kasus/bulan) mengikuti rasio teramati pada uji 10 kasus dev-set (`6 dijawab` vs `4 eskalasi_cs`).
  4. **Tarif biaya tenaga kerja & target waktu respons:** Biaya pemberi kerja (*fully-loaded cost*) staf Ops/CS/Finance di Jabodetabek diasumsikan `Rp40.000/jam` (`Rp7.040.000/bulan ÷ 176 jam kerja efektif`); target SLA deteksi gangguan kritis ditetapkan `< 1 menit` (alert WF5 Telegram) dan `< 20 menit` (interval monitor Push Uptime Kuma).
  5. **Kalibrasi ambang awal kebijakan:** Ambang stok menipis `1–3` unit, ambang durasi lambat sinkron `> 10.000 ms`, batas refund otomatis `<= Rp100.000`, dan batas confidence AI `>= 0.75` dipakai sebagai parameter fase peluncuran awal yang terkalibrasi dengan fixture uji.
- **Pertanyaan terbuka (fase produksi berikutnya):**
  1. Apakah sistem POS ke-12 merchant ke depan dapat mendukung *webhook push* perubahan stok real-time untuk melengkapi *polling* 15 menit (dan bagaimana mekanisme sinkronisasi balik pengurangan stok reservasi order H8Mart ke kasir toko)?
  2. Apakah diperlukan eskalasi approval berjenjang tingkat kedua (mis. Manajer Finance) untuk refund bernilai sangat besar (mis. `> Rp500.000`) serta berapa batas waktu maksimal (*timeout SLA*) penahanan `pending_approval` di Telegram?
  3. Kapan kebijakan eskalasi *dead-letter* perlu ditambah prosedur *replay* semi-otomatis terjadwal setelah endpoint mitra pulih (*health check* kembali `200 OK`)?
