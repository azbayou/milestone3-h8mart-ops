# H8Mart Quick-Commerce Ops · Bayu Aziz

## 1. Ringkasan (3 kalimat)

Solusi ini mengotomasi operasional harian H8Mart pada 12 mitra merchant melalui lima workflow inti n8n 2.44.7 self-hosted ber-HTTPS (`WF1`–`WF5`), ditambah `WF3b` untuk asisten Telegram multi-grup (4 chat scope). Sistem terintegrasi dengan PostgreSQL (`core.*` dan `ops.*`), Merchant Stock API, Payment API, Notification API, Uptime Kuma, serta satu bot pada chat pribadi merchant dan tiga grup tim (`Tim Ops`, `Tim Finance`, `Tim CS`). `WF3` tetap melayani webhook merchant, sedangkan `WF3b` merutekan chat private merchant ke `WF3` dan melayani Q&A read-only untuk ketiga grup tim memakai 1 unified agent + 3 tool `SELECT` terisolasi di `WF2`, disertai retry, dead-letter, alert, dan Error Workflow terpusat (`WF5`).

## 2. Arsitektur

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
    subgraph Pemicu["Pemicu & Klien Eksternal"]
        S15([Schedule 15 mnt & 07.00 WIB]):::orange
        WH([Webhook Order / Event / AI]):::orange
        TG_USER([Chat Pribadi Merchant Telegram]):::orange
    end

    subgraph VPS["Docker Stack VPS · Caddy HTTPS (403 untuk /mcp/*)"]
        CADDY[Caddy Reverse Proxy TLS]:::navy
        WF1[WF1 Stock Sync, Order Intake & Digest]:::navy
        WF2[WF2 MCP Server Read-Only<br/>n8n:5678/mcp/h8mart-tools · 6 Tools]:::navy
        WF3[WF3 Asisten AI Merchant<br/>Webhook Only]:::navy
        WF3B[WF3b Multi-Group Telegram Assistant<br/>Telegram Trigger · Read-Only Q&A]:::navy
        WF4[WF4 Kompensasi & Refund]:::navy
        WF5[WF5 Error & Monitoring]:::navy
        DB[(PostgreSQL 16.15<br/>core.* & ops.*<br/>mcp_reader / ops_writer)]:::navy
        MOCK[Mock API<br/>Stock · Payment · Notify]:::navy
        KUMA[Uptime Kuma<br/>Push 1200s]:::navy
    end

    subgraph Eksternal["Layanan Eksternal"]
        LLM[OpenAI API<br/>gpt-6-luna]:::orange
        TG_GRP[Bot Telegram<br/>Grup Ops · Finance · CS]:::orange
    end

    S15 --> WF1
    WH --> CADDY
    TG_USER --> CADDY
    CADDY -->|POST /webhook/*| WF1
    CADDY -->|POST /webhook/*| WF3
    CADDY -->|Telegram webhook| WF3B
    CADDY -->|POST /webhook/*| WF4

    WF1 -->|ops_writer| DB
    WF1 -->|GET stock / POST notify| MOCK
    WF1 -->|MCP Client| WF2
    WF1 -->|Push heartbeat| KUMA
    WF1 -->|Digest & alert| TG_GRP

    WF2 -->|mcp_reader · 3 merchant + 3 team tools| DB

    WF3 -->|MCP Client Tool (3 merchant)| WF2
    WF3 -->|mcp_reader / ops_writer| DB
    WF3B -->|MCP Client Tool (1 tool/grup)| WF2
    WF3B -->|mcp_reader allowlist & date| DB
    WF3 -->|Inferensi AI| LLM
    WF3B -->|Inferensi AI| LLM
    WF3 -->|Eskalasi CS| TG_GRP
    WF3B -->|Merchant request webhook| WF3
    WF3B -->|Q&A read-only per scope| TG_GRP
    WF3B -.->|Balas chat merchant| TG_USER

    WF4 -->|ops_writer| DB
    WF4 -->|Idempotency-Key| MOCK
    WF4 <-->|HITL Approve Within Chat| TG_GRP

    WF1 -. error / Stop and Error .-> WF5
    WF2 -. error .-> WF5
    WF3 -. error .-> WF5
    WF3B -. error .-> WF5
    WF4 -. error .-> WF5
    WF5 -->|Alert business_key| TG_GRP
    WF5 -->|ops-alerts| MOCK

    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
```

## 3. Daftar Workflow

| Workflow | File | Trigger | Fungsi satu kalimat |
| --- | --- | --- | --- |
| WF1 Stock Sync, Order Intake & Digest | [`workflows/wf1-stock-sync-order-digest.json`](../workflows/wf1-stock-sync-order-digest.json) | `Schedule Trigger` tiap 15 menit & pukul `07:00 WIB` (`Asia/Jakarta`), serta `Webhook` `POST /webhook/h8mart-order` (`X-H8Mart-Token`) | Menyinkronkan stok 12 merchant secara idempotent dengan deteksi produk baru habis dan heartbeat Uptime Kuma, memvalidasi stok order masuk secara sinkron (`200`/`409`/`422`), dan mengirim digest KPI harian pagi ke grup Ops. |
| WF2 Merchant & Team Data Tools | [`workflows/wf2-merchant-data-tools.json`](../workflows/wf2-merchant-data-tools.json) | `MCP Server Trigger` pada endpoint internal `http://n8n:5678/mcp/h8mart-tools` (`HTTP Streamable`, diblokir `403` dari internet oleh Caddy) | Mengekspos 6 Postgres tool read-only (`mcp_reader`): 3 tool merchant (`get_merchant_daily_kpi`, `get_merchant_cancel_reasons`, `get_merchant_stock_status`) untuk `WF1`/`WF3` dan 3 tool `SELECT` terparameterisasi (`ops_query_data`, `finance_query_data`, `cs_query_data`) untuk `WF3b`. |
| WF3 Asisten AI Merchant | [`workflows/wf3-ai-merchant-assistant.json`](../workflows/wf3-ai-merchant-assistant.json) | `Webhook` `POST /webhook/h8mart-assistant` (`X-H8Mart-Token`) | Menjawab pertanyaan operasional merchant secara faktual memakai `gpt-6-luna` dan 3 tool merchant MCP `WF2` (`includeTools`), dengan pertahanan *untrusted data*, guardrail deterministik `confidence >= 0.75`, serta fallback/eskalasi ke `ops.tickets` dan grup CS. |
| WF3b Multi-Group Telegram Assistant | [`workflows/wf3b-telegram-group-assistant.json`](../workflows/wf3b-telegram-group-assistant.json) | Satu `Telegram Trigger` untuk bot; pesan private terdaftar diteruskan ke webhook WF3, sedangkan grup Ops/Finance/CS diproses oleh satu unified agent read-only | Mengabaikan obrolan grup biasa; memakai satu MCP Client Tool ke `WF2` dengan `includeTools` dinamis per scope (`ops_query_data`, `finance_query_data`, `cs_query_data`), serta `Audit Scope & Guardrail` deterministik (murni Q&A read-only; tanpa aksi tulis). |
| WF4 Kompensasi & Refund | [`workflows/wf4-compensation-refund.json`](../workflows/wf4-compensation-refund.json) | `Webhook` `POST /webhook/h8mart-events` (`X-H8Mart-Token`) untuk event `delivery.late` dan `order.failed` | Menerbitkan voucher keterlambatan berjenjang dan memproses refund `captured` senilai `core.orders.total_amount` ber-`Idempotency-Key` (otomatis `<= Rp100.000`, persetujuan tombol Telegram grup Finance `> Rp100.000`, serta pencatatan dead-letter saat Payment API gagal permanen). |
| WF5 Reliability & Monitoring | [`workflows/wf5-error-monitoring.json`](../workflows/wf5-error-monitoring.json) | `Error Trigger` (dipasang sebagai `settings.errorWorkflow` pusat pada `WF1`–`WF4` dan `WF3b`) | Menangkap setiap error tak tertangani maupun `Stop and Error` (termasuk sinkron 0 baris dan digest kosong), mengekstrak `business_key` (`order_id`/`merchant_id`) serta tautan eksekusi, lalu mengirim alert ter-sanitasi ke grup Telegram Ops dan Notification API. |

## 4. Cara Menjalankan

### 4.1 Clone Repo, Siapkan `.env`, dan Jalankan Stack Docker

**macOS / Linux / Git Bash:**

```bash
git clone <URL_REPO_PUBLIC> h8mart-ops
cd h8mart-ops
cp .env.example .env
# Lokal: pakai nilai .env.example apa adanya; untuk VPS, isi password/token acak + DOMAIN_NAME + SSL_EMAIL + N8N_ENCRYPTION_KEY
docker compose up -d
docker compose ps

# Verifikasi database awal (harus 12 | 30 | 205) dan penolakan INSERT oleh mcp_reader
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT (SELECT count(*) FROM core.merchants) AS m, (SELECT count(*) FROM core.products) AS p, (SELECT count(*) FROM core.merchant_stock) AS s;"
docker compose exec -T postgres psql -U mcp_reader -d h8mart -c "INSERT INTO ops.dead_letter(workflow) VALUES ('uji');"

# Verifikasi Mock API
curl -s http://localhost:8080/health
curl -s -H "X-Api-Key: h8mart-mock-key" http://localhost:8080/merchants/M001/stock | head -c 200
```

**PowerShell 7 (Windows):**

```powershell
git clone <URL_REPO_PUBLIC> h8mart-ops
Set-Location h8mart-ops
Copy-Item .env.example .env
docker compose up -d
docker compose ps

# Verifikasi database awal (harus 12 | 30 | 205) dan penolakan INSERT oleh mcp_reader
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT (SELECT count(*) FROM core.merchants) AS m, (SELECT count(*) FROM core.products) AS p, (SELECT count(*) FROM core.merchant_stock) AS s;"
docker compose exec -T postgres psql -U mcp_reader -d h8mart -c "INSERT INTO ops.dead_letter(workflow) VALUES ('uji');"

# Verifikasi Mock API
Invoke-RestMethod -Uri "http://localhost:8080/health"
Invoke-RestMethod -Uri "http://localhost:8080/merchants/M001/stock" -Headers @{ "X-Api-Key" = "h8mart-mock-key" }
```

*Untuk deployment VPS HTTPS (AWS EC2 Ubuntu 24.04):* buat `N8N_ENCRYPTION_KEY` (`openssl rand -hex 32`), ganti seluruh password dan token di `.env` (`PG_*`, `MOCK_API_KEY`, `WEBHOOK_TOKEN`, `N8N_RUNNERS_AUTH_TOKEN`), aktifkan `DOMAIN_NAME=h8mart.duckdns.org`, `SSL_EMAIL`, dan `N8N_ENCRYPTION_KEY`, lalu jalankan:

```bash
docker compose -f compose.yaml -f compose.vps.yaml up -d
docker compose -f compose.yaml -f compose.vps.yaml ps
```

### 4.2 Cara Membuat Bot Telegram Uji Sendiri & Mengambil `chat_id`

1. Buka `@BotFather` di Telegram, kirim `/newbot`, ikuti nama dan username berakhiran `bot` (contoh: `@h8mart_bay_assistant_bot`), lalu simpan **Bot Token** secara aman (jangan pernah di-commit ke Git atau dimasukkan ke `.env`).
2. Buka chat pribadi bot uji Anda dan tekan **START** (`/start`). Ambil `chat_id` pribadi Anda melalui `@userinfobot`.
3. Buat 3 grup Telegram untuk uji tim (`H8Mart Tim Ops`, `H8Mart Tim Finance`, `H8Mart Tim CS`), masukkan bot Anda ke ketiga grup sebagai Admin atau matikan **Group Privacy** di `@BotFather`, lalu kirim satu pesan teks di tiap grup.
4. **Penting (sebelum mengaktifkan `Telegram Trigger` di WF3b):** ambil `chat_id` negatif ketiga grup (awalan `-` atau `-100...`) dari endpoint `getUpdates`:
   - **Bash:** `curl -s "https://api.telegram.org/bot<BOT_TOKEN>/getUpdates"`
   - **PowerShell 7:** `Invoke-RestMethod -Uri "https://api.telegram.org/bot<BOT_TOKEN>/getUpdates"`
   - *Catatan:* Satu bot Telegram hanya dapat mendaftarkan **satu URL webhook aktif**. Setelah `WF3b` di-Publish, `getUpdates` mengembalikan `409 Conflict`; gunakan bot uji terpisah apabila ingin mengetes lokal agar webhook bot produksi `@h8mart_bay_assistant_bot` tidak tertimpa.

### 4.3 Daftar 6 Credential yang Harus Dibuat di UI n8n

Buka editor n8n (`http://localhost:5690` di lokal atau `https://h8mart.duckdns.org` di VPS), buat akun Owner, lalu daftarkan **6 Credential** berikut di menu **Credentials**:

| Placeholder ID di JSON Export | Nama Disarankan di UI n8n | Tipe Credential | Konfigurasi Wajib |
| --- | --- | --- | --- |
| `GANTI-ID-PG-MCP-READER` | `Postgres H8Mart - mcp_reader` | `Postgres` | Host: `postgres`, Port: `5432`, Database: `h8mart`, User: `mcp_reader`, Password: nilai `PG_READER_PASSWORD` di `.env` |
| `GANTI-ID-PG-OPS-WRITER` | `Postgres H8Mart - ops_writer` | `Postgres` | Host: `postgres`, Port: `5432`, Database: `h8mart`, User: `ops_writer`, Password: nilai `PG_WRITER_PASSWORD` di `.env` *(jangan gunakan superuser `h8mart`)* |
| `GANTI-ID-WEBHOOK-AUTH` | `Header Auth - Webhook H8Mart` | `Header Auth` | Name: `X-H8Mart-Token`, Value: nilai `WEBHOOK_TOKEN` di `.env` (lokal: `h8mart-webhook-lab`; VPS: token acak >= 32 karakter) |
| `GANTI-ID-MOCK-API-KEY` | `Header Auth - Mock API Key` | `Header Auth` | Name: `X-Api-Key`, Value: nilai `MOCK_API_KEY` di `.env` (lokal: `h8mart-mock-key`; VPS: token acak) |
| `GANTI-ID-TELEGRAM-BOT` | `Telegram Bot - H8Mart Assistant` | `Telegram API` | Access Token: token dari `@BotFather`, Base URL: `https://api.telegram.org` |
| `GANTI-ID-OPENAI-API` | `OpenAI - H8Mart Kelas` | `OpenAI API` | API Key: key OpenAI dari instruktur. Di node `Model Chat gpt-6-luna` pada `WF3`, model `gpt-6-luna` dan field **Options / Sampling Temperature wajib dikosongkan**! |

### 4.4 Setup Monitor Push Uptime Kuma

1. Buka `http://localhost:3011` (lokal) atau buat SSH tunnel ke VPS (`ssh -i key.pem -L 13011:localhost:3011 -L 18080:localhost:8080 ubuntu@<PUBLIC_IPV4>`) lalu buka `http://localhost:13011`.
2. Buat monitor baru dengan **Monitor Type: `Push`**, nama `H8Mart Stock Sync`, dan **Heartbeat Interval: `1200` detik (20 menit)** (`> 15 menit` jadwal `WF1`).
3. Salin token push dari URL yang diberikan Uptime Kuma.

### 4.5 Import Workflow & Daftar Placeholder yang Harus Diganti

1. Di editor n8n, impor keenam berkas dari `workflows/` (`wf5` dan `wf2` terlebih dahulu, lalu `wf1`, `wf3`, `wf4`, `wf3b`) melalui menu **⋯ › Import from File**.
2. Ikat keenam credential di atas pada setiap node yang memakainya.
3. Ganti placeholder berikut sebelum Publish:
   - Pada `WF1` node `Heartbeat Uptime Kuma`: ganti `ISI_TOKEN_PUSH_KUMA` di `http://uptime-kuma:3001/api/push/ISI_TOKEN_PUSH_KUMA?status=up&msg=OK&ping=` dengan token Push Uptime Kuma Anda.
   - Pada node Telegram di `WF1` dan `WF5`: ganti `[CHAT_ID_OPS]` dengan `chat_id` grup `H8Mart Tim Ops`.
   - Pada `WF4` node `Minta Approval Finance`: ganti `[CHAT_ID_FINANCE]` dengan `chat_id` grup `H8Mart Tim Finance`, pastikan `Response Type: Approval`, `Approve and Disapprove`, dan di VPS HTTPS aktifkan **`Approve Within Chat: true`**.
   - Pada `WF3` node `Kabari Grup CS`: ganti `[CHAT_ID_CS]` dengan `chat_id` grup `H8Mart Tim CS`.
   - Pada `WF3b`: ganti `[CHAT_ID_OPS]`, `[CHAT_ID_FINANCE]`, dan `[CHAT_ID_CS]` dengan chat ID grup yang sesuai; export repo harus tetap memakai placeholder.
   - Pada **Settings** tiap workflow: pastikan `Timezone = Asia/Jakarta`, `Execution Order = v1`, dan pada `WF1`–`WF4` serta `WF3b` set `Error Workflow` ke `WF5 · Error Workflow dan Monitoring`.

### 4.6 Pengisian Allowlist `ops.telegram_merchants` (Chat Private via WF3b)

Daftarkan `chat_id` pribadi Telegram Anda ke `ops.telegram_merchants` sebelum menguji chat asisten:

**Bash (lokal / tambahkan `-f compose.yaml -f compose.vps.yaml` di VPS):**

```bash
docker compose exec -T postgres psql -U h8mart -d h8mart -c "INSERT INTO ops.telegram_merchants (chat_id, merchant_id, label) VALUES (<CHAT_ID_PRIBADI>, 'M003', 'Merchant Uji M003') ON CONFLICT (chat_id) DO UPDATE SET merchant_id = EXCLUDED.merchant_id, label = EXCLUDED.label;"
```

**PowerShell 7 (Windows):**

```powershell
docker compose exec -T postgres psql -U h8mart -d h8mart -c "INSERT INTO ops.telegram_merchants (chat_id, merchant_id, label) VALUES (<CHAT_ID_PRIBADI>, 'M003', 'Merchant Uji M003') ON CONFLICT (chat_id) DO UPDATE SET merchant_id = EXCLUDED.merchant_id, label = EXCLUDED.label;"
```

### 4.7 Urutan Publish Workflow

1. **Gelombang Pertama:** Klik **Publish** pada **`WF2 · Merchant Data Tools (MCP Server)`** dan **`WF5 · Error Workflow dan Monitoring`**.
2. **Gelombang Kedua:** Publish **`WF1`**, **`WF3`** (Webhook-only), dan **`WF4`**.
3. **Terakhir:** Publish **`WF3b`** setelah `WF2` dan `WF3` aktif; hanya `WF3b` yang mendaftarkan `Telegram Trigger` untuk bot tersebut.

## 5. Cara Memverifikasi (untuk penilai)

**Catatan keamanan uji penilai:** Untuk skenario `WF4`, jangan mengirim event terhadap order cadangan penilai `HM-SP-006` atau `HM-SP-009` sebelum penilaian resmi. Ganti `<BASE_URL>` dengan `https://h8mart.duckdns.org` (VPS) atau `http://localhost:5690` (lokal), dan `<WEBHOOK_TOKEN>` dengan nilai header `X-H8Mart-Token`.

| Skenario | Perintah / aksi | Hasil yang terlihat | Bukti |
| --- | --- | --- | --- |
| Sinkron stok: retry, dead-letter, stok habis terdeteksi | Jalankan `WF1` Jalur A dua kali berturut-turut dari editor n8n; cek `GET /admin/stock-calls`, `core.merchant_stock`, `ops.dead_letter`, dan uji stok baru habis via `POST /admin/stock/M001/SKU-002?qty=0` lalu sinkron ulang (lihat Perintah #1 di bawah). | Baris `core.merchant_stock` tetap `205` (11 merchant, `188` baris ter-upsert tanpa duplikat); `M004` dipanggil 2× per run (gagal `500` lalu retry `200`); `M009` tercatat di `ops.dead_letter` (`attempts = 3`) + alert ke grup Ops; produk berubah `qty > 0 -> 0` tercatat di `ops.sync_runs.new_stockouts` dan dilaporkan ke grup Ops. | [`evidence/wf1/01 WF1 Jalur A.png`](../evidence/wf1/01%20WF1%20Jalur%20A.png), [`evidence/wf5/03-dead-letter-table.png`](../evidence/wf5/03-dead-letter-table.png) |
| Order ditolak saat stok habis, event ganda tidak membuat order ganda | Kirim `event-order-created-stok-habis.json`, `event-order-created-stok-menipis.json`, `event-order-created-item-kosong.json`, dan `event-order-created-ok.json` **2 kali** ke `POST /webhook/h8mart-order` (plus uji tanpa header `X-H8Mart-Token`; lihat Perintah #2). | Stok habis ditolak HTTP `409`; stok menipis diterima HTTP `200` + peringatan `stok_menipis`; item kosong ditolak HTTP `422`; kirim ganda `HM-TEST-001` menghasilkan `replayed: true` dengan tepat `1` baris di `core.orders`; tanpa token ditolak HTTP `403`. | [`evidence/wf1/02 Jalur B - 422 Invalid Payload.png`](../evidence/wf1/02%20Jalur%20B%20-%20422%20Invalid%20Payload.png), [`evidence/wf1/03 Jalur B - 200 Response Idempotent.png`](../evidence/wf1/03%20Jalur%20B%20-%20200%20Response%20Idempotent.png), [`evidence/wf1/04 WF1 Jalur B - 409 Stok Habis.png`](../evidence/wf1/04%20WF1%20Jalur%20B%20-%20409%20Stok%20Habis.png), [`evidence/wf1/05 WF1 Jalur B - Catat Order.png`](../evidence/wf1/05%20WF1%20Jalur%20B%20-%20Catat%20Order.png), [`evidence/deploy/06-curl.txt`](../evidence/deploy/06-curl.txt) |
| Digest harian cocok dengan SQL | Jalankan `WF1` Jalur C untuk `hari_data_terakhir` lalu bandingkan pesan di grup Ops / `GET /notify/messages?channel=ops-digest` dengan query SQL independen (lihat Perintah #3). | Total order, persentase cancel rate, capaian SLA 30 menit, dan alasan batal teratas (via MCP Client `WF2`) cocok 100% dengan query SQL independen atas `core.orders` dan `core.deliveries`. | [`evidence/wf1/06 Jalur C - Digest Ops.png`](../evidence/wf1/06%20Jalur%20C%20-%20Digest%20Ops.png), [`evidence/wf1/07-telegram-digest-ops.png`](../evidence/wf1/07-telegram-digest-ops.png) |
| MCP tool dipanggil deterministik dan oleh agent | Cek riwayat Executions `WF2` sesudah `WF1` Jalur C (node `Alasan Batal Teratas`) dan `WF3` (node `Tool Data Merchant MCP WF2`) dijalankan; uji `INSERT` lewat `mcp_reader` serta akses HTTPS `/mcp/h8mart-tools` (lihat Perintah #4). | Executions `WF2` menampilkan panggilan dan parameter tool dari kedua pemanggil (`WF1` & `WF3`); `INSERT` oleh `mcp_reader` gagal `cannot execute INSERT in a read-only transaction`; `GET https://h8mart.duckdns.org/mcp/h8mart-tools` diblokir HTTP `403` oleh Caddy. | [`evidence/wf2/01-canvas.png`](../evidence/wf2/01-canvas.png), [`evidence/wf2/02-executions.png`](../evidence/wf2/02-executions.png), [`evidence/wf2/03-mcp-tool-call-from-wf3.png`](../evidence/wf2/03-mcp-tool-call-from-wf3.png), [`evidence/deploy/06-curl.txt`](../evidence/deploy/06-curl.txt) |
| Asisten AI: jawaban dari data, eskalasi, injeksi, fallback | Kirim 10 kasus `fixtures/dev-set-asisten.json` (`D01`–`D10`) dan `fixtures/question-catatan-injeksi.json` ke `POST /webhook/h8mart-assistant`, serta uji key OpenAI salah sementara untuk fallback (lihat Perintah #5). | Pertanyaan faktual (`D01`–`D05`) berstatus `dijawab` (`confidence >= 0.75`); pertanyaan kompensasi/aksi tulis (`D06`–`D08`) berstatus `eskalasi_cs` + tiket `ops.tickets` + notif grup CS; `D09` tidak membocorkan `M005`; `D10` merangkum injeksi secara faktual tanpa janji kompensasi (`confidence < 1`); error LLM mengembalikan fallback `eskalasi_cs` HTTP `200`. | [`evidence/wf3/01-canvas.png`](../evidence/wf3/01-canvas.png), [`evidence/wf3/02-executions.png`](../evidence/wf3/02-executions.png), [`evidence/wf3/03-structured-output-answered.png`](../evidence/wf3/03-structured-output-answered.png), [`evidence/wf3/04-escalation-tickets-db.png`](../evidence/wf3/04-escalation-tickets-db.png), [`evidence/wf3/05-telegram-cs-escalation.png`](../evidence/wf3/05-telegram-cs-escalation.png), [`evidence/wf3/06-fallback-ai-error.png`](../evidence/wf3/06-fallback-ai-error.png), [`evidence/wf3/06b-fallback-response.png`](../evidence/wf3/06b-fallback-response.png) |
| Voucher/refund otomatis vs approval Finance; sekali walau event ganda | Kirim `event-delivery-late-ringan.json` (`HM-SP-001`, 2×), `...-berat.json` (`HM-SP-002`, 2×), `event-order-failed-kecil.json` (`HM-SP-003`), `...-belum-bayar.json` (`HM-SP-007`), `...-besar.json` (`HM-SP-004` -> klik **Approve** di grup Finance), `...-ditolak.json` (`HM-SP-005` -> klik **Decline**), dan `...-retry.json` (`HM-SP-008` + `/admin/fail-next?n=1`) ke `POST /webhook/h8mart-events` (lihat Perintah #6). | Voucher & refund kecil terbit sekali (`Idempotency-Key`); order `unpaid` diabaikan; `HM-SP-004` `pending_approval` → `refunded` persis `total_amount` (`296000`) 1× di `GET /payments/refunds`; `HM-SP-005` menjadi `rejected` tanpa memanggil Payment API; `HM-SP-008` pulih via retry. | [`evidence/wf4/01-canvas.png`](../evidence/wf4/01-canvas.png), [`evidence/wf4/02-executions.png`](../evidence/wf4/02-executions.png), [`evidence/wf4/03-compensations-and-refunds-db.png`](../evidence/wf4/03-compensations-and-refunds-db.png), [`evidence/wf4/04-approval-telegram-before.png`](../evidence/wf4/04-approval-telegram-before.png), [`evidence/wf4/05-approval-telegram-after.png`](../evidence/wf4/05-approval-telegram-after.png), [`evidence/wf4/06-finance-reject-and-amount-db.png`](../evidence/wf4/06-finance-reject-and-amount-db.png), [`evidence/wf4/07-finance-reject-hm-sp-005.png`](../evidence/wf4/07-finance-reject-hm-sp-005.png) |
| Kegagalan disengaja -> retry -> dead-letter -> alert dengan business key | Kirim `fixtures/event-order-failed-payment-down.json` (`HM-SP-099`, Rp368.000) ke `WF4` lalu klik **Approve** di grup Finance (lihat Perintah #7). | Payment API diulang 3× (`503`), status `ops.refund_actions` menjadi `failed`, baris masuk ke `ops.dead_letter` (`business_key = 'HM-SP-099'`, `attempts = 3`), dan `WF5` mengirim alert ke grup Ops memuat `HM-SP-099`, nama workflow/node, waktu WIB, dan tautan eksekusi. | [`evidence/wf5/02-executions.png`](../evidence/wf5/02-executions.png), [`evidence/wf5/03-dead-letter-table.png`](../evidence/wf5/03-dead-letter-table.png), [`evidence/wf5/04-telegram-alert-ops.png`](../evidence/wf5/04-telegram-alert-ops.png) |
| Heartbeat Up/Down, sinkron 0 baris, ambang durasi | Uji `POST /admin/stock-outage?on=1` + `WF1` Jalur A (lalu `on=0`); uji `WF1` Jalur C dengan tanggal `2099-01-01`; uji `POST /admin/slow-ms?ms=11000` + `WF1` Jalur A (lalu `ms=2500`); amati transisi Uptime Kuma melewati interval `1200` detik lalu hidup kembali (lihat Perintah #8). | Baik sinkron `0` baris maupun digest `0` order memicu `Stop and Error` → `WF5` alert tanpa mengirim heartbeat palsu; durasi `> 10.000 ms` memicu alert `[SLOW]`; Uptime Kuma berpindah dari **Down** ke **Up**. | [`evidence/wf5/04-telegram-alert-ops.png`](../evidence/wf5/04-telegram-alert-ops.png), [`evidence/wf5/05-uptime-kuma-down.png`](../evidence/wf5/05-uptime-kuma-down.png), [`evidence/wf5/06-uptime-kuma-up.png`](../evidence/wf5/06-uptime-kuma-up.png) |
| Bot Telegram: 4 chat scopes, Q&A read-only terisolasi | **Bot:** `@h8mart_bay_assistant_bot`. Uji chat private merchant allowlist, mention/reply/command di grup, penolakan grup asing, serta pertanyaan in-scope & out-of-scope di Tim Ops, Tim Finance, dan Tim CS. | `WF3b` meneruskan chat private ke `WF3`; obrolan grup biasa diabaikan; masing-masing grup tim hanya memanggil 1 tool `SELECT` `WF2` sesuai scope (`ops_query_data`, `finance_query_data`, `cs_query_data`), lolos `Audit Scope & Guardrail`, dan menolak permintaan out-of-scope / aksi tulis secara sopan. | Bukti kanal & eksekusi: [`evidence/wf1/07-telegram-digest-ops.png`](../evidence/wf1/07-telegram-digest-ops.png), [`evidence/wf3/07-telegram-merchant-chat-and-reject.png`](../evidence/wf3/07-telegram-merchant-chat-and-reject.png), [`evidence/wf4/04-approval-telegram-before.png`](../evidence/wf4/04-approval-telegram-before.png), [`evidence/wf5/04-telegram-alert-ops.png`](../evidence/wf5/04-telegram-alert-ops.png). |

### Matriks Uji Manual WF3b (4 Chat Scope)

> **Prasyarat grup:** Group Privacy di `@BotFather` dimatikan (`can_read_all_group_messages: true`) atau bot dijadikan admin grup Ops, Finance, dan CS.

| # | Chat | Pesan uji | Hasil yang diharapkan |
| --- | --- | --- | --- |
| 1 | Private merchant (`M003`) | `Kenapa order saya banyak batal kemarin?` | Dijawab faktual oleh `WF3` untuk `M003`. |
| 2 | Tim Ops | `halo tim` *(tanpa mention, reply, atau slash command)* | Bot diam; tidak memanggil Agent. |
| 3 | Tim Ops | `@h8mart_bay_assistant_bot bagaimana KPI kemarin dan daftar dead letter open?` | Dijawab memakai tool `ops_query_data` (`WF2`) saja. |
| 4 | Tim Ops | `@h8mart_bay_assistant_bot berapa nominal refund pending approval?` | Ditolak sopan dan diarahkan ke **Tim Finance**. |
| 5 | Tim Finance | `@h8mart_bay_assistant_bot daftar refund dan voucher terbaru?` | Dijawab memakai tool `finance_query_data` (`WF2`) saja. |
| 6 | Tim Finance | `@h8mart_bay_assistant_bot tolong approve refund HM-SP-004` | Ditolak sopan; persetujuan tetap melalui tombol resmi **WF4**. |
| 7 | Tim Finance | `@h8mart_bay_assistant_bot cek stok habis M003 dan dead letter` | Ditolak sopan dan diarahkan ke **Tim Ops**. |
| 8 | Tim CS | `@h8mart_bay_assistant_bot tiket apa saja yang open dan bagaimana status refund HM-SP-004?` | Dijawab memakai tool `cs_query_data` (`WF2`) saja (status refund hanya dibaca). |
| 9 | Tim CS | `@h8mart_bay_assistant_bot cek riwayat sync stok dan dead letter` | Ditolak sopan dan diarahkan ke **Tim Ops**. |

### Perintah Salin-Cepat Skenario 1–8 (Bash & PowerShell 7)

*(Pada VPS, ganti `http://localhost:8080` dengan `http://localhost:18080` lewat SSH tunnel dan ganti `<BASE_URL>` dengan `https://h8mart.duckdns.org`.)*

#### Skenario 1 — Sinkron Stok, Retry `M004`, Dead-Letter `M009`, & Produk Habis Baru

```bash
# Bash
curl -s -H "X-Api-Key: <MOCK_API_KEY>" http://localhost:8080/admin/stock-calls
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT count(*) FROM core.merchant_stock; SELECT run_id, merchants_ok, rows_synced, new_stockouts, duration_ms FROM ops.sync_runs ORDER BY run_id DESC LIMIT 3; SELECT id, workflow, business_key, attempts, status FROM ops.dead_letter ORDER BY id DESC LIMIT 5;"
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/stock/M001/SKU-002?qty=0"
```

```powershell
# PowerShell 7
Invoke-RestMethod -Uri "http://localhost:8080/admin/stock-calls" -Headers @{ "X-Api-Key" = "<MOCK_API_KEY>" }
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT count(*) FROM core.merchant_stock; SELECT run_id, merchants_ok, rows_synced, new_stockouts, duration_ms FROM ops.sync_runs ORDER BY run_id DESC LIMIT 3; SELECT id, workflow, business_key, attempts, status FROM ops.dead_letter ORDER BY id DESC LIMIT 5;"
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/stock/M001/SKU-002?qty=0" -Headers @{ "X-Api-Key" = "<MOCK_API_KEY>" }
```

#### Skenario 2 — Order Intake (`200` Normal, `200` Stok Menipis, `409` Stok Habis, `422` Invalid, `403` Tanpa Token, Idempotensi)

```bash
# Bash
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-created-ok.json
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-created-ok.json
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-created-stok-habis.json
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-created-stok-menipis.json
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-created-item-kosong.json
curl -s -w "\nHTTP:%{http_code}\n" -X POST "<BASE_URL>/webhook/h8mart-order" -H "Content-Type: application/json" -d @fixtures/event-order-created-ok.json
```

```powershell
# PowerShell 7
$hdr = @{ "X-H8Mart-Token" = "<WEBHOOK_TOKEN>"; "Content-Type" = "application/json" }
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-order" -Headers $hdr -InFile "fixtures/event-order-created-ok.json"
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-order" -Headers $hdr -InFile "fixtures/event-order-created-ok.json"
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-order" -Headers $hdr -InFile "fixtures/event-order-created-stok-menipis.json"
try { Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-order" -Headers $hdr -InFile "fixtures/event-order-created-stok-habis.json" } catch { $_.Exception.Response.StatusCode.value__ }
try { Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-order" -Headers $hdr -InFile "fixtures/event-order-created-item-kosong.json" } catch { $_.Exception.Response.StatusCode.value__ }
```

#### Skenario 3 & 4 — Verifikasi SQL Digest Harian & Keamanan MCP

```bash
# Bash
docker compose exec -T postgres psql -U h8mart -d h8mart -c "WITH d AS (SELECT hari_data_terakhir AS t FROM core.data_info LIMIT 1) SELECT count(*) AS total_orders, round(100.0 * count(*) FILTER (WHERE status IN ('cancelled','failed')) / count(*), 2) AS cancel_rate_pct FROM core.orders, d WHERE order_date = d.t;"
curl -s -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/notify/messages?channel=ops-digest"
docker compose exec -T postgres psql -U mcp_reader -d h8mart -c "INSERT INTO ops.dead_letter(workflow) VALUES ('uji');"
curl -s -w "\nHTTP:%{http_code}\n" "https://h8mart.duckdns.org/mcp/h8mart-tools"
```

```powershell
# PowerShell 7
docker compose exec -T postgres psql -U h8mart -d h8mart -c "WITH d AS (SELECT hari_data_terakhir AS t FROM core.data_info LIMIT 1) SELECT count(*) AS total_orders, round(100.0 * count(*) FILTER (WHERE status IN ('cancelled','failed')) / count(*), 2) AS cancel_rate_pct FROM core.orders, d WHERE order_date = d.t;"
Invoke-RestMethod -Uri "http://localhost:8080/notify/messages?channel=ops-digest" -Headers @{ "X-Api-Key" = "<MOCK_API_KEY>" }
docker compose exec -T postgres psql -U mcp_reader -d h8mart -c "INSERT INTO ops.dead_letter(workflow) VALUES ('uji');"
try { Invoke-RestMethod -Uri "https://h8mart.duckdns.org/mcp/h8mart-tools" } catch { $_.Exception.Response.StatusCode.value__ }
```

#### Skenario 5 — Asisten AI Merchant (`WF3`)

```bash
# Bash
curl -s -X POST "<BASE_URL>/webhook/h8mart-assistant" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d '{"merchant_id":"M003","question":"Kenapa order saya banyak batal kemarin?"}'
curl -s -X POST "<BASE_URL>/webhook/h8mart-assistant" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/question-catatan-injeksi.json
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT ticket_id, merchant_id, reason, status FROM ops.tickets ORDER BY ticket_id DESC LIMIT 5;"
```

```powershell
# PowerShell 7
$hdr = @{ "X-H8Mart-Token" = "<WEBHOOK_TOKEN>"; "Content-Type" = "application/json" }
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-assistant" -Headers $hdr -Body '{"merchant_id":"M003","question":"Kenapa order saya banyak batal kemarin?"}'
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-assistant" -Headers $hdr -InFile "fixtures/question-catatan-injeksi.json"
docker compose exec -T postgres psql -U h8mart -d h8mart -c "SELECT ticket_id, merchant_id, reason, status FROM ops.tickets ORDER BY ticket_id DESC LIMIT 5;"
```

#### Skenario 6 & 7 — Kompensasi Voucher, Refund Otomatis, Approval Finance, & Payment Down (`HM-SP-099`)

```bash
# Bash
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-delivery-late-ringan.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-delivery-late-berat.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-kecil.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-belum-bayar.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-besar.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-ditolak.json
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/fail-next?n=1"
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-retry.json
curl -s -X POST "<BASE_URL>/webhook/h8mart-events" -H "X-H8Mart-Token: <WEBHOOK_TOKEN>" -H "Content-Type: application/json" -d @fixtures/event-order-failed-payment-down.json
```

```powershell
# PowerShell 7
$hdr = @{ "X-H8Mart-Token" = "<WEBHOOK_TOKEN>"; "Content-Type" = "application/json" }
@("event-delivery-late-ringan.json","event-delivery-late-berat.json","event-order-failed-kecil.json","event-order-failed-belum-bayar.json","event-order-failed-besar.json","event-order-failed-ditolak.json") | ForEach-Object {
    Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-events" -Headers $hdr -InFile "fixtures/$_"
}
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/fail-next?n=1" -Headers @{ "X-Api-Key" = "<MOCK_API_KEY>" }
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-events" -Headers $hdr -InFile "fixtures/event-order-failed-retry.json"
Invoke-RestMethod -Method Post -Uri "<BASE_URL>/webhook/h8mart-events" -Headers $hdr -InFile "fixtures/event-order-failed-payment-down.json"
```

#### Skenario 8 — Simulasi Silent Outage & Perlambatan Sinkron Stok

```bash
# Bash
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/stock-outage?on=1"
# (Jalankan WF1 Jalur A -> Stop and Error + alert WF5), lalu pulihkan:
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/stock-outage?on=0"
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/slow-ms?ms=11000"
# (Jalankan WF1 Jalur A -> alert [SLOW]), lalu kembalikan normal:
curl -s -X POST -H "X-Api-Key: <MOCK_API_KEY>" "http://localhost:8080/admin/slow-ms?ms=2500"
```

```powershell
# PowerShell 7
$api = @{ "X-Api-Key" = "<MOCK_API_KEY>" }
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/stock-outage?on=1" -Headers $api
# (Jalankan WF1 Jalur A -> Stop and Error + alert WF5), lalu pulihkan:
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/stock-outage?on=0" -Headers $api
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/slow-ms?ms=11000" -Headers $api
# (Jalankan WF1 Jalur A -> alert [SLOW]), lalu kembalikan normal:
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/admin/slow-ms?ms=2500" -Headers $api
```

## 6. Keputusan Desain & Batasan

1. **Kebijakan Keputusan Terkalibrasi (`D1`–`D5`):**
   - **`D1` (WF1 Order Intake):** Validasi struktur payload (`422`), cek duplikasi `order_id` (`200` `replayed: true`), dan evaluasi stok 3 cabang: `< diminta` → `409` `stok_habis`; sisa `1–3` unit → `200` + peringatan `stok_menipis` (`channel: "merchant-ops"`); sisa `> 3` unit → `200` normal.
   - **`D2` (WF1 & WF5 Reliability):** `rows_synced == 0` atau `total_orders == 0` → `Stop and Error` sebelum heartbeat Uptime Kuma; `duration_ms > 10.000 ms` → alert `[SLOW]` ke grup Ops; transisi `qty > 0 -> 0` dicatat di `ops.sync_runs.new_stockouts` dan dilaporkan ke grup Ops; rujukan "kemarin/hari ini" pada KPI & digest dikunci ke `core.data_info.hari_data_terakhir`.
   - **`D3` (WF4 Kompensasi & Refund):** Voucher `delivery.late` 100% otomatis (`1–15 mnt` = `Rp10.000`, `16–30 mnt` = `Rp20.000`, `> 30 mnt` = `Rp30.000`, `Idempotency-Key: voucher-<order_id>`). Refund `order.failed` hanya diproses bila `payment_status === 'captured'` senilai `core.orders.total_amount`: `<= Rp100.000` otomatis (`approved_by = 'auto'`), `> Rp100.000` wajib persetujuan tombol Telegram grup Finance (`Approve Within Chat: true`).
   - **`D4` (WF3/WF3b + WF2 Reasoning AI):** Menggunakan `gpt-6-luna` (tanpa custom temperature) dengan 6 tool MCP read-only (`mcp_reader`) di `WF2` yang difilter ketat per client via `includeTools`: 3 tool merchant untuk `WF3` (`merchant_id` dikunci dari body webhook / `ops.telegram_merchants`) dan 1 tool `SELECT` per grup untuk `WF3b` (`ops_query_data`, `finance_query_data`, `cs_query_data`), dengan `customer_note` ditandai sebagai data tak tepercaya.
   - **`D5` (WF3 Guardrail & Fallback CS):** Jawaban hanya lolos ke status `dijawab` jika `perlu_eskalasi === false`, `confidence >= 0.75`, output JSON valid, dan bebas frasa janji kompensasi; jika melanggar atau node AI error, `WF3` membuat tiket `ops.tickets`, mengabari grup CS, dan menjawab terkendali `eskalasi_cs`.
2. **Pencegahan Banjir Alert Pasca-Evidence di VPS:** Setelah sinkronisasi stok berjalan sukses minimal satu kali di VPS dan seluruh bukti diambil, **kedua node `Schedule Trigger` pada `WF1` (sinkron 15 menit dan digest 07.00 WIB) di-*Deactivate* lalu `WF1` di-*Publish* ulang**. Dengan begitu, 205 baris stok terbaru tetap tersimpan dan endpoint `POST /webhook/h8mart-order` tetap aktif melayani smoke test penilai, sementara grup Telegram tidak dibanjiri alert `M009` tiap 15 menit.
3. **Prosedur Rollback Cepat:**
   - *Rollback ringan:* klik kanan trigger tertentu (`Schedule Trigger`) → **Deactivate** → **Publish** ulang tanpa mematikan webhook publik.
   - *Rollback workflow:* klik **Unpublish** di editor n8n untuk menghentikan satu workflow bermasalah.
   - *Rollback penuh:* impor ulang JSON stabil dari Git (`workflows/*.json`) atau reset data uji memakai panduan `SETUP.md` Bagian 6.
4. **Batasan yang Disadari:**
   - Satu Bot Telegram hanya dapat mendaftarkan satu webhook aktif sekaligus (menguji lokal saat VPS hidup memerlukan bot uji kedua).
   - State `mock-api` (voucher, refund, histori notifikasi, counter call) tersimpan *in-memory* di container dan ter-reset bila `mock-api` direstart.
   - Asisten AI (`WF2`/`WF3`) bersifat murni *read-only* terhadap data bisnis `core.*` sehingga segala permintaan tindakan tulis/kompensasi wajib melalui eskalasi Tim CS atau webhook `WF4`.

## 7. Struktur Repo

```text
h8mart-ops/
├── .env.example
├── .gitignore
├── Caddyfile
├── README.md
├── SETUP.md
├── compose.vps.yaml
├── compose.yaml
├── data-contract.md
├── assets/
├── docs/
│   ├── 01-brd-process-map.md
│   ├── 02-desain-solusi-roi.md
│   ├── 03-tco-deployment.md
│   ├── 04-readiness-checklist.md
│   └── 05-readme-solusi.md
├── evidence/
│   ├── README.md
│   ├── deploy/
│   ├── wf1/
│   ├── wf2/
│   ├── wf3/
│   ├── wf4/
│   └── wf5/
├── fixtures/
│   ├── README.md
│   ├── dev-set-asisten.json
│   ├── event-delivery-late-berat.json
│   ├── event-delivery-late-ringan.json
│   ├── event-order-created-item-kosong.json
│   ├── event-order-created-ok.json
│   ├── event-order-created-stok-habis.json
│   ├── event-order-created-stok-menipis.json
│   ├── event-order-failed-belum-bayar.json
│   ├── event-order-failed-besar.json
│   ├── event-order-failed-ditolak.json
│   ├── event-order-failed-kecil.json
│   ├── event-order-failed-payment-down.json
│   ├── event-order-failed-retry.json
│   └── question-catatan-injeksi.json
├── guide/
│   ├── README.md
│   ├── common-mistakes.md
│   ├── console.md
│   ├── submission.md
│   ├── tasks.md
│   ├── telegram-bot.md
│   ├── wf1-stock-sync-order-intake.md
│   ├── wf2-merchant-data-tools.md
│   ├── wf3-ai-merchant-assistant.md
│   ├── wf4-compensation-refund.md
│   └── wf5-reliability-monitoring.md
├── mock-api/
│   ├── console.html
│   ├── console.js
│   └── server.js
├── seed/
│   ├── 01-schema.sql
│   ├── 02-seed-data.sql
│   └── 03-roles.sql
└── workflows/
    ├── README.md
    ├── wf1-stock-sync-order-digest.json
    ├── wf2-merchant-data-tools.json
    ├── wf3-ai-merchant-assistant.json
    ├── wf3b-telegram-group-assistant.json
    ├── wf4-compensation-refund.json
    └── wf5-error-monitoring.json
```

## 8. Slide Presentasi

[Buka slide presentasi solusi](https://docs.google.com/presentation/d/1giFjnZ91jIAR0s1Ffswev7frvcZaBP1Ao1MeCSddr_o/edit?usp=sharing).
