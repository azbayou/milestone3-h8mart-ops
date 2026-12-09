# 03 · TCO 12 Bulan + Keputusan Deployment · H8Mart Quick-Commerce Ops

**Nama:** Bayu Aziz

## 1. Opsi yang Dibandingkan

### Dasar Perhitungan Volume Eksekusi Bulanan H8Mart

Sebelum membandingkan biaya platform, beban eksekusi workflow n8n bulanan H8Mart dihitung dari trafik operasional 12 merchant Jabodetabek:

- **WF1 Jalur A (Sinkron Stok tiap 15 menit):** $4 \times 24 \times 30 = 2.880\text{ eksekusi/bulan}$.
- **WF1 Jalur C (Digest Harian 07.00 WIB):** $1 \times 30 = 30\text{ eksekusi/bulan}$.
- **WF1 Jalur B (`order.created`), WF4 (`delivery.late` & `order.failed`), WF3 (Asisten AI via Webhook), WF3b (Asisten Telegram), WF2 (panggilan MCP Server), dan WF5 (Error Workflow):** menyumbang $\pm 5.000\text{–}6.000\text{ eksekusi/bulan}$ berdasarkan laju order harian pada data seed (90 hari, ratusan order per minggu lintas 12 merchant).
- **Total beban produksi bulanan:** $\pm 8.000\text{–}9.000\text{ eksekusi/bulan}$.

Implikasi kapasitas terhadap layanan SaaS: paket **n8n Cloud Starter** (`2.500` eksekusi/bulan; €24/bulan penagihan bulanan atau €20/bulan penagihan tahunan) **tidak mencukupi** bahkan untuk jadwal sinkronisasi stok 15 menit saja (`2.880` eksekusi/bulan). Oleh karena itu, perbandingan Opsi 1 secara teknis wajib menggunakan minimal **n8n Cloud Pro** (`10.000` eksekusi/bulan) ditambah instance **PostgreSQL terkelola** terpisah karena n8n Cloud tidak menyediakan database aplikasi `h8mart` (`core.*` & `ops.*`) maupun kontainer lokal Uptime Kuma.

### Tabel Perbandingan TCO 12 Bulan (Kurs & Harga per `2026-12-01`)

| Opsi | Bentuk | Biaya awal | Biaya bulanan | Biaya 12 bulan | Catatan kepatuhan / data |
| --- | --- | ---: | ---: | ---: | --- |
| Cloud (n8n Cloud) | SaaS `n8n Cloud Pro` (10.000 eksekusi/bln) + `AWS RDS PostgreSQL db.t4g.micro` (`ap-southeast-3` Jakarta, 20 GiB `gp3`) + admin integrasi | Rp225.000 | Rp1.650.570 | **Rp20.031.840** | Infrastruktur n8n Cloud berada di luar wilayah hukum Indonesia (region cloud n8n di Uni Eropa/Frankfurt), sehingga pemrosesan payload order & data pelanggan lintas batas wajib memenuhi syarat transfer data pribadi **Pasal 56 UU No. 27 Tahun 2022 (UU PDP)** dan memerlukan eksposur endpoint DB terautentikasi antar-region. |
| Self-hosted (VPS + Docker Compose) **[Terpilih]** | 1 instance `AWS EC2 t3.small` (`ap-southeast-3` Jakarta, 2 vCPU, 2 GiB RAM + 2 GiB swap) + 20 GiB EBS `gp3` + 1 Public IPv4 + 20 GiB EBS Snapshot + Docker Compose (7 container) + DuckDNS + Caddy TLS Let's Encrypt | Rp450.000 | Rp625.286 | **Rp7.953.432** | Eksekusi workflow **tak terbatas** (unlimited). Seluruh data operasional `h8mart` (`core.*` & `ops.*`) dan kredensial tetap berada di dalam negeri (`ap-southeast-3` Jakarta), lalu lintas internal antar-kontainer (`n8n`, `WF2` MCP, `postgres`, `uptime-kuma`) terisolasi di jaringan privat Docker. |
| On-premise (server H8Mart) | Server tower entry-level (`Dell PowerEdge T150` Xeon E-2314, 16 GB RAM) + UPS `APC BVX1200LI-MS` + listrik PLN B-2 + Internet Bisnis `Biznet Metronet 1D` (100 Mbps) + admin fisik | Rp16.700.000 | Rp1.424.822 | **Rp33.797.864** *(atau Rp23.064.528 jika CapEx diamortisasi 36 bln)* | Data tersimpan lokal di kantor H8Mart, namun memiliki risiko *Single Point of Failure* (pemadaman listrik berkepanjangan, putusnya jalur fiber tunggal kantor, ketiadaan IP publik statis bawaan pada broadband reguler yang menambah biaya jika upgrade ke Dedicated) serta beban perawatan fisik. |

### Rincian Rumus, Kurs & Sumber Harga Resmi (Diakses `2026-12-01`)

Seluruh perhitungan menggunakan rumus eksplisit $\text{Biaya 12 Bulan} = \text{Biaya Awal} + (12 \times \text{Biaya Bulanan})$ dengan kurs acuan resmi Bank Indonesia tanggal **1 Desember 2026 (`2026-12-01`)**:

- **Kurs Referensi BI JISDOR (`USD/IDR`):** **Rp18.392 / USD** — Sumber: [Bank Indonesia JISDOR](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx) (diakses `2026-12-01`).
- **Kurs Transaksi BI (`EUR/IDR`):** Kurs Tengah **Rp20.076,72 / EUR** (Kurs Jual `Rp20.178,94`, Kurs Beli `Rp19.974,49`) — Sumber: [Bank Indonesia Kurs Transaksi](https://www.bi.go.id/id/statistik/informasi-kurs/transaksi-bi/default.aspx) (diakses `2026-12-01`).
- **Asumsi tarif tenaga kerja teknis / DevOps internal:** `Rp75.000 / jam`.

#### 1) Rincian Opsi 1 — Cloud (`n8n Cloud Pro` + Managed PostgreSQL Pendamping)

- **n8n Cloud Pro (10.000 eksekusi/bulan):** €60/bulan penagihan bulanan (`60 × Rp20.076,72 = Rp1.204.603/bulan`). *(Jika kontrak tahunan €50/bulan atau €600/tahun = Rp1.003.836/bulan; paket Starter €24/bulan dengan 2.500 eksekusi/bulan gugur karena kurang dari kebutuhan sinkron 2.880/bulan).* Sumber: [n8n Pricing](https://n8n.io/pricing/) (diakses `2026-12-01`).
- **PostgreSQL Pendamping (`AWS RDS PostgreSQL db.t4g.micro` Single-AZ, `ap-southeast-3` Jakarta + 20 GiB `gp3`):**
  - Compute `db.t4g.micro` (2 vCPU ARM, 1 GiB RAM): `730 jam × $0,025/jam = $18,25/bulan`. Sumber: [AWS RDS PostgreSQL Pricing](https://aws.amazon.com/rds/postgresql/pricing/) (diakses `2026-12-01`).
  - Storage EBS `gp3` 20 GiB: `20 GiB × $0,096/GB-bulan = $1,92/bulan`. Sumber: [AWS EBS Pricing](https://aws.amazon.com/ebs/pricing/) (diakses `2026-12-01`).
  - Subtotal DB Pendamping: `$20,17 × Rp18.392 = Rp370.967/bulan`.
- **Biaya Admin Pemeliharaan Integrasi & Koneksi DB:** `1 jam/bulan × Rp75.000 = Rp75.000/bulan`.
- **Biaya Awal Setup:** `3 jam × Rp75.000 = Rp225.000`.
- **Total Bulanan Opsi 1:** `Rp1.204.603 + Rp370.967 + Rp75.000 = Rp1.650.570/bulan` *(atau `Rp1.449.803/bulan` bila n8n Cloud Pro dibayar tahunan)*.
- **Total 12 Bulan Opsi 1:** `Rp225.000 + (12 × Rp1.650.570) = Rp20.031.840` *(atau `Rp17.622.636` untuk kontrak tahunan n8n Cloud Pro)*.

#### 2) Rincian Opsi 2 — Self-Hosted (`AWS EC2 ap-southeast-3 Jakarta` + Docker Compose + Caddy HTTPS)

- **Instance EC2 `t3.small` (Ubuntu 24.04 LTS, 2 vCPU, 2 GiB RAM + `/swapfile` 2 GiB):** `730 jam × $0,0264/jam = $19,272/bulan`. Sumber: [AWS EC2 On-Demand Pricing (`ap-southeast-3`)](https://aws.amazon.com/ec2/pricing/on-demand/) (diakses `2026-12-01`). *(Catatan: tipe `c7i-flex.large` 2 vCPU / 4 GiB RAM dapat dipakai bila memerlukan ruang RAM lebih lega tanpa swap).*
- **Storage EBS `gp3` (20 GiB, baseline 3.000 IOPS, 125 MB/s):** `20 GiB × $0,096/GB-bulan = $1,920/bulan`. Sumber: [AWS EBS Pricing](https://aws.amazon.com/ebs/pricing/) (diakses `2026-12-01`).
- **Public IPv4 Address (1 IP publik aktif):** `730 jam × $0,005/jam = $3,650/bulan`. Sumber: [AWS VPC Public IPv4 Pricing](https://aws.amazon.com/vpc/pricing/) (diakses `2026-12-01`).
- **Backup EBS Snapshot (20 GiB):** `20 GiB × $0,050/GB-bulan = $1,000/bulan`. Sumber: [AWS EBS Pricing](https://aws.amazon.com/ebs/pricing/) (diakses `2026-12-01`).
- **Subtotal AWS USD:** `$19,272 + $1,920 + $3,650 + $1,000 = $25,842/bulan` → `$25,842 × Rp18.392 = Rp475.286/bulan`.
- **Domain & Sertifikat HTTPS:** Subdomain DuckDNS (`Rp0/bulan`) + TLS otomatis Let's Encrypt via Caddy (`Rp0/bulan`). *(Opsional: domain komersial `.id`/`.com` ±Rp200.000/tahun bila dipakai komersial penuh).*
- **Waktu Admin / DevOps:**
  - *Biaya Awal Setup:* `6 jam × Rp75.000/jam = Rp450.000` (provisioning EC2, Security Group, swapfile, Docker Compose, Caddy HTTPS, hardening kredensial, dan setup cron backup).
  - *Pemeliharaan Rutin Bulanan:* `2 jam/bulan × Rp75.000/jam = Rp150.000/bulan` (update patch OS/image, pengecekan Uptime Kuma, uji restore bulanan).
- **Total Biaya Bulanan Opsi 2:** `Rp475.286 + Rp150.000 = Rp625.286/bulan`.
- **Total Biaya 12 Bulan Opsi 2:** `Rp450.000 + (12 × Rp625.286) = Rp7.953.432`.
- *Catatan Transparansi Evaluasi:* Selama jendela evaluasi Milestone (±9 hari), tagihan aktual AWS ditanggung oleh kredit AWS Free Tier akun peserta sesuai `SETUP.md` Bagian 7; namun perhitungan TCO 12 bulan di atas tetap memakai tarif On-Demand penuh tanpa potongan kredit sementara agar valid untuk keputusan bisnis jangka panjang.

#### 3) Rincian Opsi 3 — On-Premise (`Server Fisik Internal Kantor H8Mart`)

- **Belanja Modal (CapEx) Perangkat + Setup Awal:**
  - Entry-level tower server (`Dell PowerEdge T150` Xeon E-2314 / setara, upgrade 16 GB RAM, SSD 512 GB): `Rp14.500.000` (kisaran pasar Indonesia Rp14,5–17,5 juta).
  - UPS `APC Easy UPS BVX1200LI-MS` (1200VA/650W): `Rp1.600.000` (kisaran pasar Rp1,55–1,85 juta).
  - Setup fisik, instalasi OS Ubuntu, konfigurasi port forwarding/NAT & Docker: `8 jam × Rp75.000 = Rp600.000`.
  - **Total Biaya Awal (CapEx + Setup):** `Rp14.500.000 + Rp1.600.000 + Rp600.000 = Rp16.700.000`.
- **Biaya Operasional Bulanan (OpEx):**
  - *Listrik 24/7* (beban rata-rata server + UPS `0,12 kW`): `0,12 kW × 24 jam × 30 hari = 86,4 kWh/bulan × Rp1.444,70/kWh` (Tarif PLN Golongan Bisnis B-2) = `Rp124.822/bulan`. Sumber: [PT PLN (Persero)](https://web.pln.co.id/) (diakses `2026-12-01`).
  - *Internet Bisnis:* `Biznet Metronet 1D (100 Mbps)` = `Rp1.000.000/bulan` (belum termasuk PPN; catatan: IP publik statis penuh pada lini Biznet Dedicated mulai ±Rp6.000.000/bulan sehingga angka ini merupakan batas bawah konservatif). Sumber: [Biznet Metronet](https://www.biznetnetworks.com/business/biznet-metronet/) (diakses `2026-12-01`).
  - *Pemeliharaan Fisik, OS & Jaringan Admin:* `4 jam/bulan × Rp75.000 = Rp300.000/bulan`.
  - **Total OpEx Bulanan Opsi 3:** `Rp124.822 + Rp1.000.000 + Rp300.000 = Rp1.424.822/bulan`.
- **Total Biaya 12 Bulan Opsi 3:**
  - *Cash Outflow Tahun ke-1:* `Rp16.700.000 + (12 × Rp1.424.822) = Rp33.797.864`.
  - *Pembanding Teramortisasi (depresiasi perangkat garis lurus 36 bulan = Rp447.222/bulan):* `Rp600.000 + 12 × (Rp1.424.822 + Rp447.222) = Rp23.064.528`.

## 2. Keputusan & Justifikasi

**Opsi yang dipilih:** **Opsi 2 — Self-Hosted di VPS AWS EC2 Region Asia Pacific (Jakarta / `ap-southeast-3`) dengan Docker Compose & Caddy HTTPS**.

### Alasan Teknis dan Bisnis

1. **Efisiensi Biaya pada Beban Eksekusi Tinggi (±8.000–9.000+ eksekusi/bulan tanpa kuota per-run):** Dengan biaya 12 bulan **Rp7.953.432** (`Rp625.286/bulan`), Opsi 2 menghemat **60,3%** dibandingkan n8n Cloud Pro + RDS (`Rp20.031.840`) dan **76,5%** dibandingkan cash outflow On-Premise (`Rp33.797.864`). n8n Community Self-Hosted tidak mengenakan batas kuota eksekusi bulanan sehingga jadwal sinkronisasi 15 menit (`2.880` run/bulan) ditambah ribuan event webhook dan chat AI dapat berjalan tanpa risiko error kuota habis maupun biaya tak terduga.
2. **Isolasi Jaringan Privat Docker untuk MCP Server (`WF2`) & Database Operasional:** Seluruh komunikasi internal—pemanggilan tool MCP `http://n8n:5678/mcp/h8mart-tools` oleh `WF1`, `WF3` (difilter `includeTools` 3 tool merchant), dan `WF3b` (difilter `includeTools` 1 tool per grup Ops/Finance/CS), query `postgres:5432`, serta push heartbeat `http://uptime-kuma:3001`—berjalan di dalam bridge network Docker privat berlatensi `< 1 ms`. Endpoint MCP maupun port PostgreSQL tidak perlu dibuka ke internet publik karena Caddy secara eksplisit memblokir `/mcp/*`, `/mcp-test/*`, dan `/mcp-server/*` dengan HTTP `403`.
3. **Ketersediaan Tinggi Cloud dan Latensi Rendah Wilayah Jabodetabek:** Penempatan di pusat data AWS `ap-southeast-3` (Jakarta) menjamin redundansi catu daya serta koneksi jaringan untuk webhook Telegram HTTPS (`Approve Within Chat` di `WF4` dan bot `WF3b`), sekaligus meminimalkan latensi transaksi bagi 12 mitra merchant di Jakarta Selatan, Tangerang, dan Bekasi tanpa risiko mati listrik atau putusnya ISP kantor seperti pada On-Premise.

### Kepatuhan Hukum Data Order & Pelanggan (UU No. 27 Tahun 2022 / UU PDP)

Pemrosesan data order (`core.orders`: `customer_id`, `customer_note`, `total_amount`, `payment_status`) serta pemetaan identitas mitra (`ops.telegram_merchants`: `chat_id`, `merchant_id`, `label`) tunduk pada **Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)** (sumber resmi: [JDIH BPK RI — UU No. 27 Tahun 2022](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022), diakses `2026-12-01`):

- **Pasal 35 UU No. 27 Tahun 2022:** *"Pengendali Data Pribadi wajib melindungi dan memastikan keamanan Data Pribadi yang diprosesnya, dengan melakukan: a. penyusunan dan penerapan langkah teknis operasional untuk melindungi Data Pribadi dari gangguan pemrosesan Data Pribadi yang bertentangan dengan ketentuan peraturan perundang-undangan; dan b. penentuan tingkat keamanan Data Pribadi dengan memperhatikan sifat dan risiko dari Data Pribadi yang harus dilindungi dalam pemrosesan Data Pribadi."*
- **Diperkuat Pasal 39 ayat (1) dan (2) UU No. 27 Tahun 2022:** *"(1) Pengendali Data Pribadi wajib mencegah Data Pribadi diakses secara tidak sah. (2) Pencegahan sebagaimana dimaksud pada ayat (1) dilakukan dengan menggunakan sistem keamanan terhadap Data Pribadi yang diproses dan/atau memproses Data Pribadi menggunakan sistem elektronik secara andal, aman, dan bertanggung jawab."*

**Implementasi Teknis Langkah Pengamanan pada Rancangan Opsi 2:**

1. **Residency Data Dalam Negeri (`ap-southeast-3` Jakarta):** Database `postgres` (`h8mart`) dan volume `n8n_data` disimpan sepenuhnya di wilayah hukum Republik Indonesia, sehingga menghindari kewajiban pembuktian kesetaraan perlindungan transfer data lintas batas (**Pasal 56 UU PDP**) untuk penyimpanan inti.
2. **Enkripsi Transmisi & Penyimpanan:** Seluruh trafik webhook dan editor dienkripsi TLS 1.2/1.3 via Caddy + Let's Encrypt; kredensial di n8n dienkripsi *at-rest* memakai `N8N_ENCRYPTION_KEY`.
3. **Kontrol Akses *Least-Privilege* & Minimisasi Permukaan Serangan:** Pemisahan role PostgreSQL (`mcp_reader` dengan `default_transaction_read_only = on` vs `ops_writer`), pembatasan Security Group hanya TCP `22` (IP admin), `80`, dan `443`, pengikatan port host database/admin (`5440`, `8080`, `3011`) hanya pada `127.0.0.1` via SSH tunnel, pemblokiran `/mcp/*` dengan HTTP `403`, autentikasi Header Auth `X-H8Mart-Token` pada seluruh webhook, serta verifikasi allowlist `ops.telegram_merchants` oleh `WF3b` sebelum meneruskan chat merchant ke `WF3`.
4. **Minimisasi Data pada Log & Alert:** Pesan alert Telegram di `WF5` dan tiket CS di `WF3` hanya mencantumkan kunci operasional (`order_id`, `merchant_id`, `#ticket_id`) dengan potongan pesan error pendek tanpa menyalin data pribadi mentah pelanggan ke grup umum.

## 3. Rencana Deployment (final)

> **Catatan Rekonsiliasi Provider (Instance Evaluasi vs Target Produksi 12 Bulan):** Subbab ini merinci **target deployment produksi 12 bulan** yang direkomendasikan: **AWS EC2 `t3.small` region `ap-southeast-3` (Jakarta)** sesuai `SETUP.md` Bagian 7. Sementara itu, **instance evaluasi Milestone** yang menghasilkan seluruh bukti di `evidence/deploy/` (`01 Azure SSH Login.png`, `02 Azure VPS.png`, dst.) dijalankan di **Azure VPS** (`azureuser`) memakai kredit akun yang tersedia, dengan **spesifikasi & stack setara** (±2 vCPU, ≥2 GiB RAM + swap, 20 GiB storage, Docker Compose + Caddy HTTPS, DuckDNS, 7 container yang sama persis). Karena AWS EC2 dan Azure VM adalah VM Linux komoditas pada kisaran biaya serupa (Azure `Standard_B2s` ± 2 vCPU / 4 GiB ≈ `t3.small`/`c7i-flex.large`), angka TCO 12 bulan pada Bagian 1–2 tetap representatif, dan seluruh verifikasi fungsi (HTTPS valid, webhook `200`/`403`/`409`, `/mcp/*` diblokir `403`) identik karena stack-nya sama.

| Item | Nilai |
| --- | --- |
| Penyedia & spesifikasi instance | **AWS EC2**, Region **Asia Pacific (Jakarta / `ap-southeast-3`)**, AMI **Ubuntu Server 24.04 LTS (x86_64)**, tipe **`t3.small`** (`2 vCPU`, `2 GiB RAM` + swap file `2 GiB` persisten di `/etc/fstab`) *(atau `c7i-flex.large` `2 vCPU`, `4 GiB RAM`)*, storage **EBS `gp3` 20 GiB** (`3.000 IOPS`, `125 MB/s`). **Security Group:** inbound hanya TCP `22` (IP admin / My IP), `80` (`0.0.0.0/0`), dan `443` (`0.0.0.0/0`); port `5690`, `5440`, `8080`, dan `3011` tidak dibuka ke publik. |
| `compose.yaml`: service yang dijalankan | Dijalankan bersama override VPS (`docker compose -f compose.yaml -f compose.vps.yaml up -d`, Docker Compose `>= v2.24`), mencakup **7 container**: `n8n` (`docker.n8n.io/n8nio/n8n:2.44.7`), `task-runners` (`n8nio/runners:2.44.7`), `postgres` (`postgres:16.15-alpine`, healthcheck `pg_isready`), `mock-api` (`node:24-alpine`), `postgrest` (`postgrest/postgrest:v16.6`, internal read-only untuk H8Mart Console tanpa port host), `uptime-kuma` (`louislam/uptime-kuma:2.5.8`), dan `caddy` (`caddy:2.11.7-alpine`). |
| Variabel penting di `.env` (tanpa nilai rahasia) | Versi image terkunci (`N8N_VERSION`, `POSTGRES_VERSION`, `UPTIME_KUMA_VERSION`, `POSTGREST_VERSION`, `MOCK_API_IMAGE`, `CADDY_VERSION`); kredensial stack (`N8N_RUNNERS_AUTH_TOKEN`, `PG_SUPERUSER_PASSWORD`, `PG_READER_PASSWORD`, `PG_WRITER_PASSWORD`, `MOCK_API_KEY`, `WEBHOOK_TOKEN` — seluruhnya diganti nilai acak kuat di VPS); retensi log eksekusi (`EXECUTIONS_DATA_SAVE_ON_ERROR=all`, `EXECUTIONS_DATA_SAVE_ON_SUCCESS=all`, `EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=336`, `EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000`); serta variabel VPS (`DOMAIN_NAME`, `SSL_EMAIL`, `N8N_ENCRYPTION_KEY`) yang mengaktifkan `N8N_HOST`, `N8N_PROTOCOL=https`, `N8N_WEBHOOK_URL=https://${DOMAIN_NAME}/`, `N8N_EDITOR_BASE_URL=https://${DOMAIN_NAME}/`, dan `N8N_PROXY_HOPS=1`. Token bot Telegram & API key OpenAI disimpan terenkripsi hanya di n8n Credentials. |
| Database n8n | **SQLite bawaan n8n** (disimpan persisten di Docker volume **`n8n_data`** pada path `/home/node/.n8n`); **PostgreSQL `16.15-alpine`** digunakan terpisah dan khusus untuk database operasional `h8mart` (skema `core.*` dan `ops.*`). |
| HTTPS (domain + reverse proxy + sertifikat) | Subdomain **`h8mart.duckdns.org`** (DuckDNS yang diarahkan ke Public IPv4 VPS), dilayani reverse proxy **`Caddy 2.11.7-alpine`** yang menerbitkan dan memperbarui sertifikat TLS **Let's Encrypt** secara otomatis. Sesuai `Caddyfile`, Caddy hanya mem-proxy `n8n:5678` (`flush_interval -1`) dan memblokir `/mcp/*`, `/mcp-test/*`, serta `/mcp-server/*` dari internet publik dengan HTTP `403` (`"MCP hanya untuk workflow internal"`). |
| Production URL yang dipanggil penilai | • **WF1 Order Intake (`order.created`):** `https://h8mart.duckdns.org/webhook/h8mart-order` (`POST`, Header Auth `X-H8Mart-Token`)<br>• **WF3 Asisten AI Merchant:** `https://h8mart.duckdns.org/webhook/h8mart-assistant` (`POST`, Header Auth `X-H8Mart-Token`)<br>• **WF4 Kompensasi & Refund (`delivery.late`, `order.failed`):** `https://h8mart.duckdns.org/webhook/h8mart-events` (`POST`, Header Auth `X-H8Mart-Token`)<br>• **WF3b Asisten Telegram:** webhook HTTPS otomatis `Telegram Trigger` pada `https://h8mart.duckdns.org/webhook/...` untuk bot `@h8mart_bay_assistant_bot`; `WF2` MCP hanya diakses melalui jaringan internal |
| Backup (apa, seberapa sering, uji restore) | • **Apa yang di-backup:** (1) Database PostgreSQL `h8mart` (`core.*` & `ops.*`) via `pg_dump -Fc`; (2) Docker volume `n8n_data` (database SQLite internal n8n + kredensial terenkripsi) dan definisi JSON workflow tersanitasi di Git (`workflows/*.json`); (3) Salinan `N8N_ENCRYPTION_KEY` disimpan terpisah di password manager admin agar kredensial dapat didekripsi saat pemulihan; (4) EBS Snapshot seluruh disk `20 GiB`.<br>• **Frekuensi:** `pg_dump` dan arsip volume `n8n_data` otomatis harian pukul `02.00 WIB` (retensi lokal 7 hari + salinan off-instance), serta EBS Snapshot mingguan.<br>• **Uji restore:** Dilakukan sebelum go-live dan sebulan sekali pada container staging terisolasi: jalankan `pg_restore` ke PostgreSQL baru + pasang arsip `n8n_data` dan `N8N_ENCRYPTION_KEY`, lalu verifikasi jumlah baris `core.orders`/`ops.*` serta keterbacaan seluruh 6 n8n Credentials. |

## 4. Bukti Verifikasi

| Bukti | File |
| --- | --- |
| Login SSH ke VM Azure VPS (`azureuser`) | [`evidence/deploy/01 Azure SSH Login.png`](../evidence/deploy/01%20Azure%20SSH%20Login.png) |
| Ringkasan instance & resource group Azure VPS | [`evidence/deploy/02 Azure VPS.png`](../evidence/deploy/02%20Azure%20VPS.png) |
| Halaman editor n8n aktif di `https://h8mart.duckdns.org` (HTTPS Let's Encrypt) | [`evidence/deploy/03 n8n Homepage.png`](../evidence/deploy/03%20n8n%20Homepage.png) |
| Dashboard monitor heartbeat Uptime Kuma | [`evidence/deploy/04 Uptime Kuma.png`](../evidence/deploy/04%20Uptime%20Kuma.png) |
| Halaman H8Mart Console untuk simulasi & inspeksi order/stok | [`evidence/deploy/05 H8Mart Console.png`](../evidence/deploy/05%20H8Mart%20Console.png) |
| Pemanggilan `curl` ke Production URL HTTPS (`https://h8mart.duckdns.org`) dan blokir `/mcp/*` (`HTTP/2 403`) | [`evidence/deploy/06-curl.txt`](../evidence/deploy/06-curl.txt) |
