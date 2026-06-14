# Remittance Cost Report 2026 — Open Dataset

All-in cost of sending money across **8 major remittance corridors**, comparing **crypto rails** (USDT / USDC by network) side by side with **traditional services** (Western Union, MoneyGram, Wise, Remitly and others) at **$200** and **$1,000**.

Maintained by [ChainGain](https://chaingain.io) (Apex Digital Media LLC, Wyoming, USA). Free to use under CC BY 4.0.

📄 **Full report & charts:** https://chaingain.io/remittance-cost-report-2026/

---

## What's in here

- [`data/remittance-cost-report-2026.csv`](data/remittance-cost-report-2026.csv) — the full dataset (95 rows, 8 corridors, 19 columns)

### Corridors (US → …)
Mexico, Philippines, Nigeria, Brazil, India, Kenya, Ghana, Indonesia.

### Methods compared
- **Traditional:** Western Union, MoneyGram, Wise, Remitly, Ria, Xoom, WorldRemit, banks — plus the **World Bank corridor average**.
- **Crypto:** USDT via Polygon, USDT via TRC-20, USDC via Solana — each priced **all-in** (on-ramp + network fee + local off-ramp / P2P spread + FX spread).

### Amounts
$200 and $1,000, so you can see how fixed fees amortize on larger transfers.

---

## Methodology (short)

- **Traditional baseline:** World Bank *Remittance Prices Worldwide* (RPW), Q3 2025 — the standard global reference for remittance cost.
- **Crypto rails:** all-in cost observed live in **May 2026** — on-ramp fee + network/gas fee + the local off-ramp or P2P spread + any FX spread, for each corridor's realistic cash-out (e.g. Bitso/bank in Mexico, GCash in the Philippines, M-Pesa in Kenya, PIX in Brazil).
- **$1,000 traditional figures** are computed by amortizing the fixed fee and adding the World Bank FX margin.
- Every row carries its **source**, **collection date** and a **confidence** flag (HIGH / MEDIUM / LOW). Thin-liquidity corridors (e.g. Ghana) are flagged LOW and their wide off-ramp spread is shown openly — crypto is **not** always cheaper, and the data says so.

Full methodology, corridor notes and charts are in the [report](https://chaingain.io/remittance-cost-report-2026/).

---

## Column reference

| Column | Meaning |
|--------|---------|
| `corridor` | Send corridor, e.g. `US-Mexico` |
| `send_amount_usd` | `200` or `1000` |
| `method_type` | `traditional`, `crypto`, or `corridor_avg` (World Bank average) |
| `provider` | Service or rail, e.g. `Wise`, `USDC via Solana` |
| `network` | Blockchain network for crypto rows (Polygon / TRC-20 / Solana) |
| `offramp` | Local cash-out used for crypto rows (e.g. GCash, M-Pesa, PIX) |
| `fee_usd` | Headline / fixed fee in USD where applicable |
| `allin_pct` | **All-in cost as % of amount sent** (the headline metric) |
| `allin_usd` | All-in cost in USD |
| `network_fee_usd` | On-chain / gas fee (crypto rows) |
| `p2p_spread_pct` / `offramp_fee_pct` / `fx_spread_pct` | Component spreads (crypto rows) |
| `speed` | Settlement speed |
| `source_name` / `source_url` | Where the figure comes from |
| `collected_date` | When it was collected |
| `confidence` | `HIGH` / `MEDIUM` / `LOW` |
| `notes` | Per-row caveats and assumptions |

> A negative `allin_pct` reflects a promotional FX rate better than mid-market (the recipient receives slightly more than the spot conversion).

---

## How to cite

> ChainGain (Apex Digital Media LLC). *Remittance Cost Report 2026: Crypto vs Traditional Remittance Costs by Corridor.* 2026. https://chaingain.io/remittance-cost-report-2026/ — CC BY 4.0.

A machine-readable citation is in [`CITATION.cff`](CITATION.cff).

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — use it anywhere, including commercially, with attribution to ChainGain and a link back to the report.

## Corrections

Found an error, or a better source for a corridor? Open an issue, or email **contact@chaingain.io**. Corrections are handled under our [editorial policy](https://chaingain.io/editorial-policy/#corrections).
