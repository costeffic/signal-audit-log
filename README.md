# Retail Legends — Pre-Market Cryptographic Signal Audit Log

Official third-party immutable timestamp mirror for **[Retail Legends (costeffic.com)](https://costeffic.com/audit-log/)**.

## Purpose

Every US trading evening — before **10:00 pm New York time** and more than 11 hours before the next **9:30 am ET** market open — Retail Legends seals its active proprietary US equity engines' next-session orders, open positions, and standby lists into a single salted canonical JSON document and commits its **SHA-256 hash** to this public repository.

Because GitHub records independent third-party commit timestamps and each entry hash-chains to the prior day (`chain_sha256`), it is mathematically impossible to backdate signals, edit past calls after the market opens, or silently delete losing sessions.

## Protocol (`RetailLegends-PreOpen-SHA256-Chain-v1`)

1. **Pre-Market Commitment (`commitments/YYYY-MM-DD.json`)**
   - Committed strictly before `YYYY-MM-DD 09:30 ET` market open.
   - Contains **only** public metadata (`session`, `as_of`, `committed_utc`, `payload_sha256`, `prev_chain_sha256`, `chain_sha256`, `reveal_after`).
   - Protected by a fresh **256-bit cryptographic salt** so active member signals cannot be brute-forced or inferred before the reveal date.
2. **Delayed Public Reveal (`reveals/YYYY-MM-DD.json`)**
   - Automatically published **30 calendar days** after each trading session.
   - Contains the exact canonical salted JSON preimage whose raw UTF-8 SHA-256 matches the pre-market `payload_sha256` bit-for-bit.
3. **Independent Verification**
   - Run locally with `sha256sum`:
     ```bash
     sha256sum reveals/YYYY-MM-DD.json
     ```
   - Or verify right in your browser at **[https://costeffic.com/audit-log/](https://costeffic.com/audit-log/)**.
   - Check the GitHub commit history on `commitments/YYYY-MM-DD.json` to confirm the third-party timestamp precedes the 9:30 am ET US opening bell.

## Files

- `ledger.json` — Complete chronological hash-chained public ledger.
- `commitments/` — Per-session pre-market SHA-256 commitments.
- `reveals/` — 30-day delayed canonical preimages for independent verification.

*Repository: https://github.com/costeffic/signal-audit-log · Website: https://costeffic.com/audit-log/ · Educational publication only, not investment advice.*
