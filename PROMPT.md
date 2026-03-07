Build an OpenClaw skill called "30 Crypto Revenue Workflows" in the directory ~/Projects/crypto-workflows/skills/crypto-workflows/.

Create these files: SKILL.md, README.md

---

## What this skill does

A collection of 30 copy-paste prompts for crypto-native OpenClaw workflows. Covers morning signal routines, on-chain intel, market monitoring, GitHub monetization, Reddit distribution, CT content creation, and portfolio tracking. Each workflow is one prompt — paste it, it works.

---

## SKILL.md format

```yaml
---
name: crypto-workflows
version: 1.0.0
description: 30 copy-paste prompts for crypto-native OpenClaw workflows. Morning signals to CT posts — all covered.
author: capitalflow93
price: free
tags: [crypto, workflows, prompts, productivity, bitcoin, trading, content]
---
```

---

## The 30 Workflows

Write each workflow as a numbered section with: a bold title, one sentence description, and the exact copy-paste prompt in a code block.

Organize into 6 categories:

### Category 1: Morning Intelligence (5 workflows)
1. **Daily Sentiment Brief** — Pull Fear & Greed, BTC funding rate, ETH basis, and top crypto news into a 5-line morning brief
2. **Polymarket Momentum Scan** — Find markets with the most volume movement in the last 24h and surface the top 3 opportunities
3. **Whale Alert Digest** — Check recent large wallet movements on BTC and ETH; summarize any unusual patterns
4. **Funding Rate Snapshot** — Pull BTC and ETH funding rates from OKX; flag anything above 0.05% or below -0.03% as a signal
5. **Fear & Greed Context** — Get the current F&G index, compare to 7-day and 30-day averages, and tell me what that means for position sizing

### Category 2: On-Chain & Market Intel (5 workflows)
6. **Liquidation Heatmap** — Fetch major liquidation levels for BTC from Coinglass; identify the nearest cluster above and below spot
7. **Options Flow Brief** — Check Deribit for large BTC/ETH options trades today; surface any unusual put/call positioning
8. **Arb Scanner** — Check BTC and ETH spot vs perp prices across Binance, OKX, and Bybit; flag any spread above 0.1%
9. **Kalshi vs Polymarket** — Find the same event on both Kalshi and Polymarket; check if prices differ by more than 3 points
10. **Social Sentiment Check** — Pull Reddit crypto sentiment and LunarCrush data for BTC; compare to price action over 24h

### Category 3: GitHub & Skill Distribution (5 workflows)
11. **Star Count Check** — Check GitHub star counts on all my repos at github.com/capitalflow93; flag any that gained 5+ stars overnight
12. **New Issue Triage** — List all open issues across my GitHub repos; summarize each and suggest a one-line response
13. **README Optimizer** — Read the README for [repo name]; rewrite the first paragraph to be more compelling using the Jack Butcher voice style (short, punchy, contrast pairs)
14. **Skill Launch Checklist** — Walk me through the 10-step checklist before publishing a new OpenClaw skill: SKILL.md frontmatter, README quality, GitHub topics, payment instructions, Solana address present, pricing set
15. **Competitor Scan** — Search GitHub for new OpenClaw skills published in the last 7 days; list them with download counts if available

### Category 4: Reddit & Community Distribution (5 workflows)
16. **Reddit Post Drafter** — Write a Reddit post for r/CryptoCurrency announcing [skill name]; use ANALYSIS flair format, no self-promotion tone, lead with the data
17. **Comment Karma Builder** — Find the top 5 posts on r/algotrading from the last 24h; write genuine technical comments I can post to build karma
18. **Subreddit Scanner** — Check r/CryptoCurrency, r/algotrading, and r/ClaudeAI for posts about crypto tools or OpenClaw skills; summarize what's getting traction
19. **AMA Prep** — Prepare 10 questions and answers I might face if I did an AMA on r/algotrading about my crypto signal tools
20. **Cross-Post Planner** — Given this post [paste post], suggest the best 5 subreddits to cross-post it to and what flair to use on each

### Category 5: CT / Twitter Content (5 workflows)
21. **Daily Alpha Post** — Pull today's top crypto signal (F&G, funding, or whale movement); write a tweet in Jack Butcher style (10 words max, lowercase, contrast pair)
22. **Thread Drafter** — Write a 5-tweet thread about [topic] in Jack Butcher style: first tweet hooks with data, last tweet links to the tool
23. **Reply Finder** — Search Twitter for posts about Polymarket, liquidations, or whale wallets with 50-500 replies in the last 6h; list the top 5 for engagement
24. **First Reply Generator** — Given this tweet [paste tweet], write a reply that adds a data point or contrarian angle; aim to be the first reply for top visibility
25. **Weekly Performance Post** — Summarize this week's signals from my tools (F&G range, key liquidation events, Polymarket winners); write a single tweet showing the track record

### Category 6: Portfolio & Revenue Tracking (5 workflows)
26. **USDC Payment Checker** — Check if any USDC has been received at Solana address GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv in the last 24h; report amount and sender
27. **Revenue Summary** — Read all PROJECT.md files in workspace/projects/; summarize current status, total potential monthly revenue, and biggest blockers
28. **BTC Price Context** — Get current BTC price, 24h change, and 30-day high/low; give me one sentence on where we are in the current range
29. **Portfolio Heat Check** — Given these positions [paste], check current prices and tell me which are up/down vs entry; calculate unrealized PnL
30. **Weekly Review Prompt** — Run through my full weekly review: GitHub stars, Reddit karma, Twitter followers, skills published, USDC received, open blockers, next week priorities

---

## README.md

Write a compelling README:
- Open: "30 workflows. Copy. Paste. Done."
- Problem: most crypto tools need configuration; these work immediately
- List all 6 categories with 2-3 sentence description each
- Show 3 example workflows as previews (pick the most compelling ones)
- Installation: copy SKILL.md to OpenClaw skills directory
- End: "Free. No API keys. All public data."

No em dashes. No puffery words. Direct and punchy throughout.

---

## Git commit

After creating all files:
```
cd ~/Projects/crypto-workflows
git add -A
git commit -m "feat: crypto-workflows skill v1.0.0 — 30 copy-paste crypto workflows"
```

Then notify:
```
openclaw system event --text "Done: Built crypto-workflows skill — 30 copy-paste crypto workflows" --mode now
```
