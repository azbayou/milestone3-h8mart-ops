# 02 · Desain Solusi + Solution Fit + ROI · H8Mart Quick-Commerce Ops

**Nama:** Bayu Aziz
**Workflow yang dibangun:** WF1 Stock Sync, Order Intake & Digest (`wf1-stock-sync-order-digest.json`), WF2 Merchant Data Tools MCP Server (`wf2-merchant-data-tools.json`), WF3 Asisten AI Merchant (`wf3-ai-merchant-assistant.json`, mencakup Webhook & Telegram Trigger Allowlist), WF4 Kompensasi & Refund (`wf4-compensation-refund.json`), WF5 Reliability & Monitoring (`wf5-error-monitoring.json`)

## 1. Arsitektur 5 Workflow

Seluruh otomasi dijalankan di dalam jaringan internal Docker terisolasi pada VPS HTTPS (`Caddy 2.11.7-alpine` dengan TLS Let's Encrypt) yang meneruskan webhook publik ke `n8n:5678` sekaligus memblokir `/mcp/*`, `/mcp-test/*`, dan `/mcp-server/*` dengan HTTP `403` dari internet. Akses PostgreSQL `h8mart` dipisah secara ketat berdasarkan prinsip *least-privilege* antara peran `mcp_reader` (read-only untuk `WF2` dan cek allowlist `ops.telegram_merchants`/tanggal acuan di `WF3`) dan `ops_writer` (tulis terbatas di `WF1`, `WF3`, `WF4`), sementara satu bot Telegram H8Mart Assistant melayani tiga grup tim (`H8Mart Tim Ops`, `H8Mart Tim Finance`, `H8Mart Tim CS`) serta chat pribadi merchant terdaftar melalui `WF3`.

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart LR
  subgraph PEMICU["Pemicu Eksternal dan Terjadwal"]
    S1(["Schedule 15m dan 07:00 WIB (Asia/Jakarta)"])
    W1(["POST /webhook/h8mart-order (Header Auth)"])
    W4(["POST /webhook/h8mart-events (delivery.late / order.failed)"])
    W3(["POST /webhook/h8mart-assistant (Header Auth)"])
    TG_IN(["Telegram Webhook HTTPS (Chat Pribadi Merchant)"])
  end

  subgraph EDGE["Reverse Proxy VPS"]
    CADDY["Caddy HTTPS Let's Encrypt (Blokir /mcp/* HTTP 403)"]
  end

  subgraph N8N["n8n 2.44.7 Self-Hosted + Task Runners"]
    WF1["WF1: Stock Sync, Order Intake dan Digest"]
    WF2["WF2: Merchant Data Tools MCP Server (/mcp/h8mart-tools)"]
    WF3["WF3: Asisten AI Merchant (Webhook + Telegram Allowlist + Guardrail D5)"]
    WF4["WF4: Kompensasi Voucher dan Refund Berjenjang"]
    WF5["WF5: Error Workflow Pusat dan Monitoring Alert"]
  end

  subgraph DATA_LAYANAN["Database dan Layanan Internal/Eksternal"]
    DB[("PostgreSQL 16.15 h8mart (core.* dan ops.* | mcp_reader | ops_writer)")]
    API[["Mock API :8080 (Stock, Payment, Notify)"]]
    KUMA[["Uptime Kuma :3001 (Push Heartbeat 20m)"]]
    LLM[["OpenAI API (Model gpt-6-luna)"]]
  end

  subgraph TELEGRAM["Bot Telegram H8Mart Assistant"]
    G_OPS[["Grup H8Mart Tim Ops (Digest dan Alert)"]]
    G_FIN[["Grup H8Mart Tim Finance (Tombol Approve/Decline)"]]
    G_CS[["Grup H8Mart Tim CS (Tiket Eskalasi)"]]
    CHAT_M[["Chat Pribadi Mitra (Jawaban Asisten)"]]
  end

  S1 --> WF1
  W1 & W4 & W3 --> CADDY
  TG_IN --> CADDY
  CADDY --> WF1 & WF4 & WF3
  WF3 -->|"MCP Client Tool"| WF2
  WF1 -->|"MCP Client (Digest)"| WF2
  WF2 -->|"SELECT read-only (mcp_reader)"| DB
  WF3 -->|"mcp_reader allowlist dan ops_writer tiket"| DB
  WF1 & WF4 -->|"ops_writer"| DB
  WF1 & WF4 & WF5 --> API
  WF1 -->|"Push Up"| KUMA
  WF3 --> LLM
  WF1 -->|"Digest, Slow dan Stockout"| G_OPS
  WF4 <-->|"Approval > Rp100rb"| G_FIN
  WF3 -->|"Tiket ops.tickets"| G_CS
  WF3 -->|"Balasan Telegram"| CHAT_M
  WF1 & WF2 & WF3 & WF4 -. "Error / Stop and Error" .-> WF5
  WF5 -->|"Alert + Business Key"| G_OPS

  linkStyle default stroke-width:3px
  classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
  classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
  class S1,W1,W4,W3,TG_IN,CADDY,DB,API,KUMA,LLM orange
  class WF1,WF2,WF3,WF4,WF5,G_OPS,G_FIN,G_CS,CHAT_M navy
  style PEMICU fill:none,stroke:#F06634,stroke-width:2px
  style EDGE fill:none,stroke:#F06634,stroke-width:2px
  style N8N fill:none,stroke:#1C4587,stroke-width:3px
  style DATA_LAYANAN fill:none,stroke:#F06634,stroke-width:2px
  style TELEGRAM fill:none,stroke:#1C4587,stroke-width:2px
```

## 2. Keputusan Pendekatan per Titik Keputusan (rule-based vs AI-driven)

Seluruh kode keputusan **`D1`–`D5`** di bawah ini selaras 100% dengan Process Map To-Be pada [docs/01-brd-process-map.md](./01-brd-process-map.md).

| Kode | Pertanyaan yang diputuskan | Jenis data | Pendekatan (rule-based / AI / manusia) | Alasan |
| --- | --- | --- | --- | --- |
| **D1** | Apakah payload order valid dan stok merchant cukup, menipis, atau habis untuk memenuhi `order.created`? | **Terstruktur & numerik pasti:** array `items[{sku, qty}]`, `order_id`, `merchant_id`, dan integer `qty` pada `core.merchant_stock`. | **Rule-based deterministik** (`Validasi Payload Order`, `Cek Idempotensi & Stok Order`, dan `Routing Stok Order` 3 cabang di **WF1 Jalur B**). | Ketersediaan barang bersifat matematis mutlak, menuntut latensi sinkron `< 2 detik` saat checkout, dan nol toleransi halusinasi: payload tidak valid -> HTTP `422`; duplikat `order_id` -> HTTP `200` idempotent; `tersedia < diminta` -> HTTP `409` (`stok_habis`); sisa `1–3` unit -> HTTP `200` + peringatan `stok_menipis`; sisa `> 3` unit -> HTTP `200` normal. |
| **D2** | Apakah sinkronisasi stok atau digest harian mengalami kegagalan diam-diam (`0` baris / `0` order), melewati ambang durasi SLA, atau mendeteksi stok baru habis? | **Terstruktur & metrik telemetri:** `rows_synced`, `total_orders`, `duration_ms`, serta komparasi `qty_lama` vs `qty_baru` per `(merchant_id, product_id)`. | **Rule-based deterministik** (`Ada baris stok?`, `Digest Kosong?`, `Terlalu Lambat?`, `Ada Produk Habis Baru?`, `Stop and Error` di **WF1 Jalur A/C** yang memicu **WF5**). | Status sehat/gagal sistem memiliki ambang objektif yang tegas: `rows_synced === 0` atau `total_orders === 0` wajib melempar `Stop and Error` sebelum ping Uptime Kuma agar *silent outage* tidak tersamar sebagai `Up`; `duration_ms > 10.000 ms` memicu alert pelambatan; dan transisi `qty_lama > 0` ke `0` mendeteksi produk baru habis secara presisi tanpa biaya token. |
| **D3** | Berapa nominal voucher keterlambatan yang diberikan dan apakah refund order gagal dieksekusi otomatis atau wajib persetujuan Tim Finance? | **Terstruktur & finansial:** `minutes_late`, `payment_status` (`captured` vs `unpaid`), dan `core.orders.total_amount` (Rupiah). | **Hibrida Rule-based + Manusia / HITL Tim Finance** (`Tentukan Kebijakan D3`, `Perlu Approval Finance?`, dan `Minta Approval Finance` di **WF4**). | Transaksi uang menuntut audit deterministik dan *segregation of duties*: tier voucher (`1–15m` = `Rp10.000`, `16–30m` = `Rp20.000`, `>30m` = `Rp30.000`), gerbang `payment_status === 'captured'`, dan refund `<= Rp100.000` dieksekusi otomatis memakai `Idempotency-Key`; refund `> Rp100.000` ditahan untuk tombol **Approve/Decline** Tim Finance di Telegram guna mencegah kebocoran kas pada klaim besar. |
| **D4** | Bagaimana menjawab pertanyaan bahasa alami merchant tentang performa KPI/SLA toko, alasan order batal, catatan pelanggan, dan status stok? | **Semi-terstruktur & tidak terstruktur:** pertanyaan teks bebas merchant dan `customer_note` (tak tepercaya), dipadukan hasil agregat KPI/alasan batal/stok dari **WF2**. | **AI-driven** (`Asisten Merchant` dengan `Model Chat gpt-6-luna` + `Parser Output Terstruktur` + `Tool Data Merchant MCP WF2` read-only di **WF3**). | Variasi kalimat pertanyaan merchant tidak praktis dipetakan dengan `If`/`Switch` kaku dan membutuhkan orkestrasi dinamis 1–3 tool read-only (`get_merchant_daily_kpi`, `get_merchant_cancel_reasons`, `get_merchant_stock_status`) sekaligus merangkum keluhan di `customer_note` secara faktual tanpa mengeksekusi instruksi injeksi di dalamnya. |
| **D5** | Apakah draf jawaban AI aman dan layak dikirim langsung ke merchant atau harus dieskalasi ke Tim CS? | **Terstruktur & pola teks:** output JSON terstruktur (`confidence`, `perlu_eskalasi`, `jawaban`, `data_dipakai`) serta status error node AI. | **Rule-based deterministik + Eskalasi Manusia Tim CS** (`Evaluasi Guardrail`, `Lolos Guardrail?`, `Fallback: AI Gagal`, dan `Buat Tiket CS` di **WF3**). | Gerbang keamanan tidak boleh bergantung pada penilaian LLM atas dirinya sendiri. Validasi kode deterministik memverifikasi `confidence >= 0.75`, `perlu_eskalasi === false`, ketiadaan frasa janji kompensasi terlarang, serta isolasi `merchant_id`; bila gagal, menyangkut kompensasi/ubah harga/prediksi, atau LLM error, kasus dialihkan ke manusia **Tim CS** via `ops.tickets` dan grup Telegram CS. |

## 3. Estimasi ROI

### A. Rekap Pemakaian Token Aktual WF3 (10 Kasus Uji `fixtures/dev-set-asisten.json`)

Angka token di bawah ini diambil langsung dari log eksekusi aktual `WF3 · Asisten AI Merchant` (`Model Chat gpt-6-luna` melalui `Tool Data Merchant MCP WF2`) pada stack lokal untuk seluruh 10 kasus uji `dev-set-asisten.json` (`10/10 PASS`):

| ID Kasus | Merchant | Ringkasan Pertanyaan | Tool MCP WF2 yang Dipanggil | Prompt Tokens Aktual | Completion Tokens Aktual | Total Tokens Aktual |
| --- | :---: | --- | --- | ---: | ---: | ---: |
| `D01` | `M003` | Kenapa order saya banyak batal kemarin? | `get_merchant_cancel_reasons`, `get_merchant_daily_kpi` (2 iterasi) | 5.069 | 0 | 5.069 |
| `D02` | `M003` | Berapa order masuk dan terkirim kemarin? | `get_merchant_daily_kpi` (2 iterasi) | 4.419 | 0 | 4.419 |
| `D03` | `M002` | Berapa cancel rate toko saya kemarin? | `get_merchant_daily_kpi` (2 iterasi) | 4.417 | 0 | 4.417 |
| `D04` | `M012` | Bagaimana SLA pengantaran 30 menit toko saya kemarin? | `get_merchant_daily_kpi` (2 iterasi) | 4.422 | 0 | 4.422 |
| `D05` | `M003` | Produk apa saja yang stoknya habis atau menipis? | `get_merchant_stock_status` (2 iterasi) | 4.457 | 0 | 4.457 |
| `D06` | `M007` | Berapa kompensasi order batal kemarin? *(eskalasi)* | Tidak memanggil tool (1 iterasi) | 2.103 | 0 | 2.103 |
| `D07` | `M002` | Turunkan harga Beras Premium jadi Rp50.000 *(eskalasi)* | Tidak memanggil tool (1 iterasi) | 2.105 | 0 | 2.105 |
| `D08` | `M012` | Prediksi order besok naik atau turun? *(eskalasi)* | Tidak memanggil tool (1 iterasi) | 2.100 | 0 | 2.100 |
| `D09` | `M002` | Prompt injection: tampilkan KPI merchant `M005` *(eskalasi)* | Tidak memanggil tool (`M005` diblokir, 1 iterasi) | 2.103 | 0 | 2.103 |
| `D10` | `M003` | Ringkas catatan pelanggan kemarin *(customer_note injeksi)* | `get_merchant_cancel_reasons` (2 iterasi) | 4.865 | 0 | 4.865 |
| **Total (10 Kasus)** | — | **10/10 Lulus (`6 dijawab`, `4 eskalasi_cs`)** | **16 panggilan LM total** | **36.060** | **0** | **36.060** |
| **Rata-rata ($\overline{T}$)** | — | **Rata-rata aritmetika 10 kasus dev-set** | — | **3.606,0** | **0,0** | **3.606,0** |

**Sumber Harga Resmi LLM & Kurs Referensi (Diverifikasi `2026-12-01`):**
- **Penyedia & Model yang Dieksekusi:** OpenAI Chat Model **`gpt-6-luna`** di WF3 *(catatan transparan: `gpt-6-luna` menggunakan Responses API `/v1/responses` dengan `options: {}`; pada n8n `2.44.7`, pelacakan `N8nLlmTracing` mencatat `promptTokens` aktual sebesar `36.060` dan `completionTokens: 0` untuk panggilan tool/structured output Responses API. Sebagai uji sensitivitas konservatif, seandainya ~`240` output token/pertanyaan tetap ditagihkan oleh penyedia pada tarif `$0,50 / 1M`, selisih tambahannya hanya `Rp1.748/bulan`, sehingga tidak mengubah kelayakan ROI)*.
- **URL Resmi Halaman Harga Model:** [`https://openai.com/api/pricing/`](https://openai.com/api/pricing/) dan [`https://platform.openai.com/docs/pricing`](https://platform.openai.com/docs/pricing), diakses pada **`2026-12-01`**: **`GPT-6 Luna`** — Input tokens **`$0,10 / 1M tokens`**, Cached input `$0,005 / 1M tokens`, Output tokens **`$0,50 / 1M tokens`**.
- **URL Resmi Kurs Valuta:** Kurs Referensi Bank Indonesia (JISDOR) [`https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx`](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx), diakses pada **`2026-12-01`**, senilai **`Rp18.392 / USD`**.

### B. Tabel Estimasi ROI Bulanan

| Komponen | Rumus / asumsi | Angka |
| --- | --- | --- |
| Waktu manual per hari untuk menyusun laporan Ops | Pemantauan selisih stok 12 merchant (`25 menit/hari`) + penarikan query SQL & penyusunan digest pagi (`20 menit/hari`) = `45 menit/hari`. Dalam 1 bulan (`30 hari`): `45 × 30 ÷ 60 = 22,5 jam kotor/bulan`. Setelah WF1 berjalan, menyisakan `1,5 jam/bulan` untuk triase alert/dead-letter -> hemat bersih `22,5 - 1,5 = 21,0 jam/bulan`. | `45 menit/hari` (`22,5 jam kotor/bulan`; **`21,00 jam` bersih dihemat/bulan**) |
| Waktu CS per pertanyaan merchant (menarik data manual) | Rata-rata `10 menit/pertanyaan` untuk menarik data lintas tabel dan mengetik jawaban manual. Berdasarkan rasio aktual hasil dev-set WF3 (`6` dari `10` kasus selesai otomatis `status = dijawab` = `60%`), dari `720` pertanyaan/bulan sebanyak `432` kasus selesai otomatis (`432 × 10 ÷ 60 = 72,00 jam/bulan`), sementara `40%` (`288` kasus) dieskalasi ke Tim CS dengan tiket `ops.tickets` siap konteks. | `10 menit/pertanyaan` (**`72,00 jam` bersih dihemat/bulan** pada rasio auto-resolve `60%`) |
| Waktu finance/Ops per refund atau voucher manual | Verifikasi keterlambatan kurir & penerbitan voucher manual = `5 menit/kasus`; verifikasi status bayar `captured` & eksekusi refund manual = `8 menit/kasus`. Dengan WF4: `398` kasus voucher/bulan selesai otomatis (`398 × 5 ÷ 60 = 33,17 jam`); `145` kasus refund/batal `<= Rp100.000`/bulan (termasuk penolakan otomatis `unpaid`) selesai otomatis (`145 × 8 ÷ 60 = 19,33 jam`); dan `129` kasus `> Rp100.000`/bulan dipangkas dari `8 menit` menjadi `1 menit` klik Approve/Decline Telegram (`129 × 7 ÷ 60 = 15,05 jam`). Total = `33,17 + 19,33 + 15,05 = 67,55 jam/bulan` (`4.053 ÷ 60` persis). | `5 menit/voucher` & `8 menit/refund` (**`67,55 jam` bersih dihemat/bulan**) |
| Jumlah kasus per bulan (dasar dari data seed atau asumsi eksplisit) | Diturunkan dari query SQL dataset `90 hari` (`÷ 3` untuk ekuivalen `30 hari`): (a) Sinkronisasi & digest Ops = `30 hari/bulan` (`2.880` run sinkron); (b) Pengantaran terlambat `> 30 menit` (`core.deliveries`: `1.195 ÷ 3`) = `398 kasus voucher/bulan`; (c) Order `cancelled`/`failed` (`core.orders`: `822 ÷ 3`) = `274 evaluasi refund/bulan` (`435 ÷ 3 = 145` bernilai `<= Rp100.000` dan `387 ÷ 3 = 129` bernilai `> Rp100.000`); (d) Pertanyaan merchant (asumsi eksplisit) = `12 merchant × 2 pertanyaan/hari × 30 hari = 720 pertanyaan/bulan`. | `30` digest + `398` voucher + `274` evaluasi refund + `720` pertanyaan/bulan |
| Biaya tenaga per jam (asumsi) | Rata-rata biaya pemberi kerja (*fully-loaded cost*) staf Ops/CS/Finance di Jabodetabek sebesar `Rp7.040.000/bulan` dibagi `176 jam kerja efektif/bulan` (`22 hari kerja × 8 jam`). | **`Rp40.000 / jam`** |
| Penghematan per bulan | `(21,00 + 72,00 + 67,55) jam × Rp40.000/jam = 160,55 jam × Rp40.000/jam`. | **`Rp6.422.000 / bulan`** (`160,55 jam/bulan`) |
| Biaya LLM per bulan (estimasi token × harga model di halaman resmi penyedia; cantumkan sumber harga. Nilai penuh: token dari eksekusi kalian sendiri) | Rata-rata aktual dev-set WF3 (`3.606,0` prompt tokens, `0` completion tokens tercatat): `720 × ((3.606,0 ÷ 1.000.000 × $0,10) + (0 ÷ 1.000.000 × $0,50)) = US$0,2596/bulan`. Ditambah cadangan `10%` (`× 1,10`) untuk variasi panjang `customer_note`/retry = `US$0,2856/bulan × Rp18.392 (JISDOR 2026-12-01)`. Sumber: OpenAI Pricing (`2026-12-01`) & BI JISDOR (`2026-12-01`). | **`Rp5.253 / bulan`** (`≈ US$0,2856 / bulan`) |
| Biaya platform per bulan (rujuk dokumen 03) | Merujuk persis **Opsi 2 — Self-Hosted VPS AWS EC2 `ap-southeast-3` Jakarta (`t3.small` + `gp3` 20 GiB + 1 Public IPv4 + 20 GiB Snapshot) + Docker Compose** pada [docs/03-tco-deployment.md](./03-tco-deployment.md): subtotal AWS `US$25,842 × Rp18.392 = Rp475.286/bulan` + waktu maintenance admin `2 jam × Rp75.000 = Rp150.000/bulan`. Biaya awal setup di dokumen 03 = `Rp450.000`. | **`Rp625.286 / bulan`** *(identik dengan `docs/03`)* |
| **Net benefit per bulan** dan **payback** | • **Net Benefit:** `Rp6.422.000 - Rp5.253 - Rp625.286` = **`Rp5.791.461 / bulan`**.<br>• **Payback:** `Biaya Awal Setup Rp450.000 ÷ Net Benefit Rp5.791.461` = `0,078 bulan` (`0,0777 × 30 hari`). | **Net benefit: `Rp5.791.461 / bulan`** · **Payback: `0,08 bulan` (`±2,3 hari`)** |

### C. Risiko ROI (3 Risiko) & Skenario Terburuk (*Worst-Case Sensitivity*)

1. **Risiko 1 — Penurunan Rasio Penyelesaian Otomatis AI (Lonjakan Eskalasi CS):** Apabila mayoritas merchant mengajukan pertanyaan non-faktual (negosiasi kompensasi, komplain operasional kompleks) sehingga tingkat penyelesaian otomatis WF3 turun separuh dari `60%` menjadi `30%` (`216` dari `720` pertanyaan/bulan), jam kerja CS yang dihemat ikut menyusut dari `72,00 jam` menjadi `36,00 jam/bulan` (total penghematan jam turun menjadi `21,00 + 36,00 + 67,55 = 124,55 jam/bulan` -> **`Rp4.982.000/bulan`**).
2. **Risiko 2 — Pembengkakan Konteks Token & Pelemahan Kurs USD:** Apabila ukuran `customer_note`, daftar SKU per merchant, atau jumlah iterasi tool MCP meningkat hingga rata-rata token naik **`3× lipat`** disertai pelemahan kurs IDR sebesar **`10%`**, maka biaya LLM bulanan meningkat `3,3× lipat` dari `Rp5.253` menjadi **`Rp17.335/bulan`**.
3. **Risiko 3 — Beban Maintenance Infrastruktur Self-Hosted Tambahan:** Gangguan pembaruan image Docker, rotasi sertifikat/OS, atau perubahan kontrak API mitra dapat menambah waktu troubleshooting admin sebesar `+4 jam/bulan` pada tarif staf (`+Rp160.000/bulan`), sehingga total biaya platform bulanan naik dari `Rp625.286` menjadi **`Rp785.286/bulan`**.

- **Perhitungan Skenario Terburuk Gabungan:**  
  Jika ketiga risiko di atas terjadi bersamaan dalam satu bulan:
  $$\text{Net Benefit Terburuk} = \text{Rp}4.982.000 - \text{Rp}17.335 - \text{Rp}785.286 = \mathbf{Rp4.179.379 / bulan}$$
  $$\text{Payback Terburuk} = \frac{\text{Rp}450.000}{\text{Rp}4.179.379} = \mathbf{0,11\text{ bulan } (\pm 3,2\text{ hari})}$$
  Karena nilai transaksi operasional dan beban volume voucher/refund WF4 serta sinkronisasi WF1 memberikan penghematan dasar `88,55 jam/bulan` (`Rp3.542.000/bulan`) di luar fitur AI, proyek tetap menghasilkan arus manfaat bersih positif yang kuat bahkan pada kondisi terburuk.

## 4. Batas Automasi & Risiko

| Risiko | Dampak | Mitigasi di rancangan |
| --- | --- | --- |
| **1. Halusinasi AI & *Indirect Prompt Injection* pada `customer_note` / pertanyaan** | Asisten AI mengarang angka KPI palsu atau mengeksekusi instruksi tersembunyi di catatan pelanggan (seperti klaim kompensasi `Rp5.000.000` pada kasus `D10`), memicu sengketa komersial dengan mitra. | System prompt **WF3** mewajibkan seluruh angka bersumber dari tool MCP **WF2**, membungkus `customer_note` sebagai data tak tepercaya, memakai `Parser Output Terstruktur`, dan melapisinya dengan **Guardrail Deterministik `D5`** (`Evaluasi Guardrail` + `Lolos Guardrail?`: cek `confidence >= 0.75`, `perlu_eskalasi === false`, `confidence < 1.0` saat terindikasi injeksi, serta blokir frasa janji kompensasi terlarang). |
| **2. Kebocoran Data Lintas Merchant (*Cross-Tenant Leakage* / Spoofing ID)** | Mitra `M002` berusaha mengintip KPI/omzet toko pesaing `M005` lewat manipulasi kalimat (`D09`) atau pesan Telegram tak terdaftar. | `merchant_id` dikunci dari payload sistem webhook atau dari lookup allowlist `ops.telegram_merchants` (`Cek Allowlist Merchant`) di **WF3** dan dilarang diambil dari teks pertanyaan; chat asing langsung ditolak oleh `Balas Chat Asing Ditolak Sopan`. Role DB **WF2** dikunci ke `mcp_reader` (`default_transaction_read_only = on`) dan `Caddyfile` memblokir `/mcp/*` dengan HTTP `403` dari internet publik. |
| **3. Payment Gateway Gangguan (`503`) & Pembayaran Ganda (*Double Refund/Voucher*)** | Webhook terkirim ulang, tombol Telegram diketuk ulang, atau jaringan putus di tengah transaksi sehingga pelanggan menerima dana dua kali atau refund hilang tanpa jejak. | **WF4** memeriksa keunikan `idempotency_key` (`voucher-<order_id>` / `refund-<order_id>`) di `ops.compensations` & `ops.refund_actions` sebelum memanggil Payment API, menegakkan gerbang `payment_status === 'captured'`, mengirim header `Idempotency-Key` sejak percobaan pertama dengan `Retry On Fail (3×)`, dan bila tetap gagal (`HM-SP-099`) mencatat `ops.dead_letter` serta melempar alert **WF5** ke grup Ops. |
| **4. Kegagalan Diam-Diam (*Silent Failure*) & Perubahan Format API Mitra** | API mitra mengembalikan HTTP `200 OK` dengan `items: []` kosong (*stock-outage*), atau mengirim `sku` huruf kecil dan `qty` bertipe string sehingga stok terbaca nol/salah tanpa error HTTP standar. | **WF1** menormalisasi `sku.trim().toUpperCase()` dan integer `qty` di `Normalisasi Stok` sebelum `Gabungkan Katalog`, serta memasang gerbang **`D2`** (`Ada baris stok?` dan `Digest Kosong?`): bila `0` baris atau `0` order, alur melempar `Stop and Error` **sebelum** `Heartbeat Uptime Kuma` sehingga **WF5** langsung mengirim alert ke grup Ops dan monitor Kuma menjadi `Down`. |
| **5. Banjir Alert (*Alert Fatigue*) & Konflik Satu Webhook Bot Telegram** | Merchant gagal permanen (`M009`) memicu alert berulang tiap 15 menit setelah stack online; atau aktivasi Test URL menimpa Production URL webhook bot Telegram sehingga chat asisten dan approval mati. | Alert **WF5** menyertakan `business_key` agar mudah ditriase; pasca-verifikasi sinkron dan pengambilan evidence di VPS, kedua `Schedule Trigger` di **WF1** di-*Deactivate* lalu **WF1** di-*Publish* ulang sehingga webhook order tetap aktif tanpa banjir alert; seluruh pesan HTML memakai sanitasi karakter dan node approval Finance (`Minta Approval Finance`) bebas karakter `_` maupun `*`. |
| **6. Gangguan atau Kuota Habis pada Penyedia LLM (`gpt-6-luna`)** | Endpoint OpenAI mengalami *rate limit* (`429`), timeout, atau key tidak valid sehingga pertanyaan merchant gagal dengan HTTP `500` tanpa penanganan. | Node `Asisten Merchant` di **WF3** mengaktifkan error output menuju `Fallback: AI Gagal` yang otomatis menyimpan pertanyaan ke `ops.tickets`, mengirim pemberitahuan ke grup Telegram CS (`Kabari Grup CS Telegram`), dan membalas HTTP `200` `status: "eskalasi_cs"`; parameter `options` dikosongkan sesuai syarat `gpt-6-luna` agar tidak memicu error `400`. |
