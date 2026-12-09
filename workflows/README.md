# workflows/

Taruh export JSON **terbaru** WF1-WF5 dan WF3b di folder ini, satu file per workflow (WF5 = Error Workflow; WF3 menangani webhook merchant, sedangkan WF3b menangani Telegram 4 scope).

| File | Workflow |
| --- | --- |
| `wf1-<nama>.json` | WF1 Stock Sync, Order Intake dan Digest |
| `wf2-<nama>.json` | WF2 Merchant & Internal Team Data Tools (MCP Server; 6 tool read-only `mcp_reader`) |
| `wf3-<nama>.json` | WF3 Asisten AI Merchant (Webhook-only, `includeTools` 3 tool merchant) |
| `wf3b-telegram-group-assistant.json` | WF3b Multi-Group Telegram Assistant (merchant private diteruskan ke WF3; grup Ops, Finance, dan CS memakai 1 unified agent Q&A read-only sesuai scope) |
| `wf4-<nama>.json` | WF4 Kompensasi dan Refund |
| `wf5-<nama>.json` | WF5 Reliability dan Monitoring |

Sebelum commit, cek file export:

- [ ] ID credential di export diganti `GANTI-ID-<nama>` (mis. `GANTI-ID-PG-OPS`)
- [ ] Token push Uptime Kuma diganti `ISI_TOKEN_PUSH_KUMA` langsung di file (jangan memakai `$env`)
- [ ] Token bot Telegram dan key OpenAI tidak ada di file
- [ ] Placeholder `[CHAT_ID_OPS]`, `[CHAT_ID_FINANCE]`, dan `[CHAT_ID_CS]` tetap digunakan; tidak ada chat ID asli di export

Daftar periksa lengkap sebelum push terakhir: [guide/submission.md](../guide/submission.md#checklist-sebelum-push-terakhir).
