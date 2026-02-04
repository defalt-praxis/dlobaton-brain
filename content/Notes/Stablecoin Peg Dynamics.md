# Stablecoin Peg Dynamics

> **TL;DR:** Stablecoin pegs are maintained by primary-market arbitrage (mint/redeem), not secondary markets — when redemption infrastructure fails, pegs break non-linearly.

---

## Core Idea

A researcher modeled stablecoin de-pegs using **mean-field game theory** to understand what keeps USDC/USDT at $1.00 and what causes them to break.

### Two Markets for Stablecoins

**Primary market:**
- Authorized participants can **mint** (deposit $1, get 1 USDC) or **redeem** (return 1 USDC, get $1)
- This arbitrage mechanism enforces the peg: if USDC trades below $1, buy it and redeem for profit; if above $1, mint and sell

**Secondary market:**
- Open trading on exchanges (Coinbase, Binance, Uniswap)
- Prices can drift based on supply/demand
- But arbitrageurs keep it close to $1 by using the primary market

### When Pegs Break

**Key insight from the paper:**
Primary-market arbitrage is what *actually* maintains the peg. Secondary markets just reflect what's happening in the primary.

**Breakdown scenarios:**
1. **Primary rail impaired** — Can't mint/redeem (issuer problems, banking issues, regulatory freeze)
2. **Non-linear threshold crossed** — If the peg drifts too far, arbitrageurs can't profitably bring it back (liquidity crunch)

**Historical examples:**
- USDC de-peg March 2023 (Silicon Valley Bank failure → redemption uncertainty)
- UST collapse (algorithmic stablecoin, no real redemption mechanism)

When primary arbitrage is intact, secondary markets self-correct quickly. When it's impaired, **no amount of secondary market activity** can restore the peg reliably.

---

## So What?

**For stablecoin holders:**
The health of the peg depends on **redemption infrastructure**, not trading volume or liquidity. Monitor:
- Is the issuer solvent? (Can they honor redemptions?)
- Are banking rails functional? (Can authorized participants actually move dollars?)
- Is there regulatory uncertainty? (Could redemptions be frozen?)

These are the **systemic risks**, not normal market volatility.

**Commercial opportunity:**
Build a **stablecoin health monitor** that tracks:
- Mint/redeem activity vs secondary market spreads
- Primary-market stress indicators (redemption delays, authorization changes)
- Historical de-peg event analysis
- Alert system for institutions with stablecoin exposure

**Why this matters now:**
USDC + USDT combined market cap is over $300B. They're **systemically important** to crypto markets. Institutions holding them need real-time risk monitoring, not just price tracking.

**Product spec:**
- API-first: deliver real-time peg health scores
- Freemium model: basic metrics free, advanced alerts paid
- Data sources: On-chain mint/redeem events, exchange price feeds, issuer disclosures
- Alert when primary-market stress exceeds historical thresholds

**Investment thesis:**
Stablecoins are infrastructure for crypto markets. As they grow, risk management tools for them become valuable. Early movers in "stablecoin risk intelligence" could capture this emerging category.

**Regulatory angle:**
As stablecoin regulation clarifies (Hong Kong licensing in March 2026, US debates ongoing), **compliant stablecoins with robust redemption infrastructure** will dominate. Tools that help assess which stablecoins are actually stable become critical for institutions.

---

## Links

- [[Systems Thinking]] — Stablecoin pegs are a balancing loop: primary-market arbitrage counteracts secondary-market drift
- [[Expected Value]] — When redemption uncertainty rises, expected value of holding stablecoins drops even before the peg breaks
- [[Leverage]] — Stablecoins are leverage for crypto markets (used as collateral, trading pairs) — their stability is a systemic lever

---

*Source: ArXiv paper via market-knowledge.md — "Who Restores the Peg? A Mean-Field Game Approach to Stablecoin Dynamics", q-fin, 2026*
