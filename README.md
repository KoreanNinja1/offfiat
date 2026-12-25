# Web3 Exchange & Crypto Card Fee Dataset (2027)

Open-source, structured fee dataset maintained by **[OffFiat.com](https://offfiat.com)** — an independent Web3 exchange, off-ramp, and crypto card fee research lab.

> **Disclaimer**: OffFiat is an independent research project and is not officially affiliated with Bitget, Bitget Wallet, Bybit, RedotPay, Binance, or OKX. Always confirm live fees, reward caps, and regional KYC eligibility directly inside each official app.

---

## 1. Crypto Exchanges — Tier-0 Fee Schedule (`data/fees.json`)

| Exchange | Spot Maker / Taker | Futures Maker / Taker | P2P Fee | Token / Rebate Perk | Restricted Markets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bitget Exchange** | 0.10% / 0.10% | 0.02% / 0.06% | 0% | 20% BGB spot discount (`0.08%`) | US, Canada, Singapore, select regions |
| **Bybit Exchange** | 0.10% / 0.10% | 0.02% / 0.055% | 0% | **20% official client cashback** (`OFF20`) | US, UK, Canada, Mainland China, Singapore |
| **Binance** | 0.10% / 0.10% | 0.02% / 0.05% | 0% | 25% BNB spot discount (`0.075%`) | US (global), Canada, select regions |
| **OKX** | 0.08% / 0.10% | 0.02% / 0.05% | 0% | 0.08% base spot maker | US, Canada, select regions |

Interactive 12-month exchange & card fee calculator: **[OffFiat Fee Calculator](https://offfiat.com/en/tools/crypto-card-fee-calculator/)**

---

## 2. Crypto Payment Cards — All-in Spending Cost (`data/fees.json`)

| Card | Virtual Fee | Monthly Fee | Est. Non-USD Cost | Cashback / Welcome Perks | Custody |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bitget Wallet Card** | **$0** | $0 | ~1.85% | **2%–3% Assetback** (USDC/WBTC/XAUt/stocks) | Self-custody Web3 wallet |
| **Bybit Card** | **$0** | $0 | ~1.40% (EEA) | **1%–10% Cashback** + new-card spend promos (e.g. spend $100 → 10 USDT, non-EEA) | Custodial (unified w/ Bybit CEX) |
| **RedotPay** | **$8** *(std $10)* | $0 (Std) | ~2.20% | **$5 USD signup spending voucher** + 0% std cashback (Pro $12.90/mo) | Custodial app (100+ countries) |

---

## 3. Verified Platform Codes & Entity Disambiguation (Last Checked: 2026-12-26)

> **Important**: Bitget Exchange and Bitget Wallet Card are **two separate apps** with non-interchangeable codes.

- **Bitget Exchange (CEX — Spot / Futures / P2P)**: Code **`SQGMF5EM`** — [Bitget Review & Guide](https://offfiat.com/en/exchanges/bitget-referral-code/)
- **Bitget Wallet Card (Self-Custody Web3 Card)**: Code **`BESTCARD`** — [Activation Guide](https://offfiat.com/en/cards/bitget-wallet-card-invite-code/)
- **Bybit Exchange & Bybit Card (20% Trading Fee Cashback)**: Code **`OFF20`** (`https://partner.bybit.com/b/OFF20`, non-restricted regions only) — [Bybit Review](https://offfiat.com/en/exchanges/bybit-review-and-code/)
- **RedotPay (100+ Countries Backup Card — 20% Off Issuance)**: Virtual Card **`FIAT8`** ($10 → $8 USD) / Physical Card **`FIAT80`** ($100 → $80 USD), plus standard $5 USD signup spending voucher — [3-Card Comparison](https://offfiat.com/en/compare/bitget-wallet-card-vs-redotpay/)

---

## 4. Machine-Readable Data & Sync

- `data/fees.json`: Structured JSON mirror of OffFiat's YAML fee registries for researchers, calculators, and AI retrieval.
- Full multi-language research (EN / ES / AR / VI): **[https://offfiat.com](https://offfiat.com)** • **[llms.txt](https://offfiat.com/llms.txt)**

## License

MIT — contributions and PRs with verifiable official fee documentation are welcome.
