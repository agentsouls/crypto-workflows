# 30 Crypto Revenue Workflows

30 workflows. Copy. Paste. Done.

---

## The Problem

Most crypto tools need configuration. API keys. Webhooks. A dev environment. By the time you're set up, the signal is gone.

These workflows need none of that. Each one is a single prompt. Paste it into OpenClaw, get the output. Every workflow uses public data. Nothing to install.

---

## What's Included

### Morning Intelligence
Five prompts for starting the day with signal instead of noise. Daily sentiment brief, Polymarket momentum scan, whale alert digest, funding rate snapshot, and Fear & Greed context with position sizing guidance. Takes under 5 minutes. Replaces an hour of tab-switching.

### On-Chain & Market Intel
Five prompts for reading the market below the surface. Liquidation heatmaps, options flow, arb scanning across Binance/OKX/Bybit, Kalshi vs Polymarket price comparison, and social sentiment vs price divergence. The kind of edge that used to require a Bloomberg terminal.

### GitHub & Skill Distribution
Five prompts for building and distributing tools. Star count monitoring, issue triage, README rewrites in Jack Butcher style, a pre-publish skill checklist, and competitor scanning. Useful if you're building in public.

### Reddit & Community Distribution
Five prompts for distributing content without sounding like a marketer. Reddit post drafting with ANALYSIS flair format, karma-building comments for r/algotrading, subreddit scanning for what's getting traction, AMA prep, and cross-post planning with flair recommendations.

### CT / Twitter Content
Five prompts for writing crypto content that actually gets engagement. Daily alpha posts in Jack Butcher style, 5-tweet thread drafts, reply finder for high-engagement threads, first reply generator with contrarian angles, and weekly performance summaries under 240 characters.

### Portfolio & Revenue Tracking
Five prompts for knowing where you stand. USDC payment checker for a Solana address, revenue summary across all projects, BTC price context with range percentile, unrealized PnL calculator, and a full weekly review prompt that covers GitHub, Reddit, Twitter, skills, payments, and next week's priorities.

---

## Example Workflows

**Funding Rate Snapshot**

```
Fetch the current 8-hour funding rates for BTC and ETH perpetual swaps on OKX. Compare to the 7-day average. Flag: above 0.05% = longs overextended, below -0.03% = shorts overextended. Return: current rate, 7d average, signal (bullish/bearish/neutral), and one sentence on what this means for open positions.
```

**Daily Alpha Post**

```
Pull today's most significant crypto signal — choose from: Fear & Greed index move, BTC funding rate spike, or largest whale transaction. Write one tweet about it in Jack Butcher style: 10 words max, all lowercase, contrast pair preferred (X when Y, not X but Y). No hashtags. No emoji. Lead with the data point, end with the implication.
```

**USDC Payment Checker**

```
Check if any USDC has been received at Solana address GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv in the last 24 hours. Use the Solana blockchain explorer or Helius API. Return: total USDC received, number of transactions, sender addresses (abbreviated), and timestamps. If nothing received, say "no payments in 24h".
```

---

## Installation

Copy `SKILL.md` to your OpenClaw skills directory:

```
cp SKILL.md ~/.openclaw/skills/crypto-workflows/SKILL.md
```

Or clone this repo and point OpenClaw at the skills folder.

---

## Payment

If this saves you time, send USDC on Solana:

`GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv`

---

Free. No API keys. All public data.
