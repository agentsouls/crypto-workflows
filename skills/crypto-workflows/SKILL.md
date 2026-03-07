---
name: crypto-workflows
version: 1.0.0
description: 30 copy-paste prompts for crypto-native OpenClaw workflows. Morning signals to CT posts — all covered.
author: capitalflow93
price: free
tags: [crypto, workflows, prompts, productivity, bitcoin, trading, content]
---

# 30 Crypto Revenue Workflows

A collection of 30 copy-paste prompts for crypto-native OpenClaw workflows. Each workflow is one prompt — paste it, it works.

---

## Category 1: Morning Intelligence

### 1. Daily Sentiment Brief
Pull the current Fear & Greed index, BTC funding rate, ETH basis, and top 3 crypto news headlines into a 5-line morning brief. Format: one line per data point, plain text, no fluff.

```
Pull the current Fear & Greed index, BTC perpetual funding rate on Binance, ETH futures basis (spot vs 3-month), and the top 3 crypto news headlines from the last 12 hours. Return exactly 5 lines: F&G index and label, BTC funding rate with signal flag, ETH basis with signal flag, news headline 1, news headline 2. Plain text only.
```

---

### 2. Polymarket Momentum Scan
Find Polymarket markets with the most volume movement in the last 24h and surface the top 3 opportunities.

```
Search Polymarket for the top 3 markets by volume change in the last 24 hours. For each market: name, current yes/no prices, 24h volume, and a one-sentence take on whether the pricing looks efficient or off. Focus on markets with >$50k total volume. Return as a numbered list.
```

---

### 3. Whale Alert Digest
Check recent large wallet movements on BTC and ETH and summarize any unusual patterns.

```
Pull the last 12 hours of whale wallet movements for BTC and ETH — transactions above $1M USD. Identify any patterns: exchange inflows, cold wallet consolidations, or unusual timing clusters. Summarize in 5 bullet points. Flag anything that historically precedes a price move of >2%.
```

---

### 4. Funding Rate Snapshot
Pull BTC and ETH funding rates from OKX and flag anything above 0.05% or below -0.03% as a signal.

```
Fetch the current 8-hour funding rates for BTC and ETH perpetual swaps on OKX. Compare to the 7-day average. Flag: above 0.05% = longs overextended, below -0.03% = shorts overextended. Return: current rate, 7d average, signal (bullish/bearish/neutral), and one sentence on what this means for open positions.
```

---

### 5. Fear & Greed Context
Get the current F&G index, compare to 7-day and 30-day averages, and interpret for position sizing.

```
Get the current Crypto Fear & Greed index value and label. Pull the 7-day average and 30-day average. Compare all three and tell me: is sentiment expanding or contracting? Based on historical patterns at this F&G level, what does this mean for position sizing — reduce, hold, or add? Give a one-paragraph answer.
```

---

## Category 2: On-Chain & Market Intel

### 6. Liquidation Heatmap
Fetch major liquidation levels for BTC from Coinglass and identify the nearest cluster above and below spot.

```
Fetch current BTC liquidation levels from Coinglass. Identify the largest liquidation cluster above current spot price and the largest below. For each: price level, estimated liquidation size in USD, and distance from spot as a percentage. End with one sentence on which side has more risk.
```

---

### 7. Options Flow Brief
Check Deribit for large BTC/ETH options trades today and surface any unusual put/call positioning.

```
Pull today's large options trades on Deribit for BTC and ETH — focus on trades above $500k notional. Identify: dominant strikes, expiry dates, put/call ratio, and any unusual block trades. Flag if the flow is hedging-dominant or speculative. Return as a 5-bullet summary.
```

---

### 8. Arb Scanner
Check BTC and ETH spot vs perp prices across Binance, OKX, and Bybit and flag any spread above 0.1%.

```
Check current BTC and ETH spot prices and perpetual futures prices on Binance, OKX, and Bybit. Calculate the spread between spot and perp for each pair on each exchange. Flag any spread above 0.1% as a potential arbitrage signal. Return a table: Exchange | Pair | Spot | Perp | Spread % | Signal.
```

---

### 9. Kalshi vs Polymarket
Find the same event on both Kalshi and Polymarket and check if prices differ by more than 3 points.

```
Find an active event that exists on both Kalshi and Polymarket — preferably a major macro or crypto event with >$100k volume on each platform. Compare the yes price on both. If they differ by more than 3 percentage points, flag it as a potential cross-platform arb. Return: event name, Kalshi price, Polymarket price, spread, and whether the spread is actionable given fees.
```

---

### 10. Social Sentiment Check
Pull Reddit crypto sentiment and LunarCrush data for BTC and compare to price action over 24h.

```
Pull current Reddit crypto sentiment score and LunarCrush social volume and sentiment for BTC over the last 24 hours. Compare to BTC price action in the same window. Tell me: is social sentiment leading or lagging price? Is there a divergence? End with one sentence on what this suggests for the next 12-24 hours.
```

---

## Category 3: GitHub & Skill Distribution

### 11. Star Count Check
Check GitHub star counts on all repos at github.com/capitalflow93 and flag any that gained 5+ stars overnight.

```
Check GitHub star counts for all public repositories at github.com/capitalflow93. Compare current counts to counts from 24 hours ago (use the GitHub API starred_at data). Flag any repo that gained 5 or more stars in the last 24 hours. Return: repo name, total stars, 24h gain, and a link to the repo.
```

---

### 12. New Issue Triage
List all open issues across my GitHub repos and summarize each with a suggested one-line response.

```
List all open GitHub issues across all public repositories at github.com/capitalflow93. For each issue: repo name, issue title, issue number, date opened, and a suggested one-line response I can post as a comment. Prioritize issues opened in the last 48 hours. Return as a numbered list.
```

---

### 13. README Optimizer
Read the README for a given repo and rewrite the first paragraph using the Jack Butcher voice style.

```
Read the README for [repo name] at github.com/capitalflow93/[repo name]. Rewrite the first paragraph using the Jack Butcher voice: short sentences, lowercase preferred, contrast pairs (X vs Y), no adjectives, lead with the problem or the result. Return the original paragraph, then the rewrite, then a one-line explanation of what changed and why.
```

---

### 14. Skill Launch Checklist
Walk through the 10-step pre-publish checklist for a new OpenClaw skill.

```
Walk me through the 10-step checklist before publishing a new OpenClaw skill. Check each item for the skill in my current workspace: 1) SKILL.md frontmatter complete (name, version, description, author, price, tags), 2) README quality (hook, problem, solution, example), 3) GitHub topics set, 4) Payment instructions present in README, 5) Solana address present, 6) Pricing set (free or paid), 7) No broken links, 8) Example prompts tested and working, 9) Version number follows semver, 10) SKILL.md and README in correct directory. Return pass/fail for each item with a fix if failed.
```

---

### 15. Competitor Scan
Search GitHub for new OpenClaw skills published in the last 7 days.

```
Search GitHub for repositories tagged with "openclaw" or "openclaw-skill" that were created or updated in the last 7 days. List each: repo name, author, description, star count, and when it was last updated. Sort by stars descending. Return up to 10 results.
```

---

## Category 4: Reddit & Community Distribution

### 16. Reddit Post Drafter
Write a Reddit post for r/CryptoCurrency announcing a skill using ANALYSIS flair format.

```
Write a Reddit post for r/CryptoCurrency announcing [skill name]. Use the ANALYSIS flair format: lead with data or a concrete finding, not a product pitch. Structure: title (under 300 chars, data-first), body paragraph 1 (the problem with numbers), body paragraph 2 (what the tool does and how), body paragraph 3 (example output or result), closing line with GitHub link. No self-promotion tone. No "I built this" opener.
```

---

### 17. Comment Karma Builder
Find the top 5 posts on r/algotrading from the last 24h and write genuine technical comments.

```
Find the top 5 posts on r/algotrading from the last 24 hours by upvote count. For each post: post title, score, comment count, and a genuine technical comment I can post that adds value — a data point, a counterexample, a relevant tool, or a methodology question. Comments should be 3-5 sentences, specific, no self-promotion. Return as a numbered list.
```

---

### 18. Subreddit Scanner
Check r/CryptoCurrency, r/algotrading, and r/ClaudeAI for posts about crypto tools or OpenClaw skills.

```
Check the top 20 posts from the last 48 hours on r/CryptoCurrency, r/algotrading, and r/ClaudeAI. Find posts about crypto tools, automation, AI workflows, or OpenClaw skills. For each relevant post: subreddit, title, score, comment count, and a one-line summary of why it's getting traction. Return only posts with >50 upvotes.
```

---

### 19. AMA Prep
Prepare 10 questions and answers for an AMA on r/algotrading about crypto signal tools.

```
Prepare 10 questions and answers I might face if I did an AMA on r/algotrading about my crypto signal tools and OpenClaw skills. Mix of technical questions (methodology, backtesting, data sources), skeptical questions (why free, what's the catch, accuracy claims), and practical questions (how to use it, what stack). Answers should be honest, technical, and 3-5 sentences each. Return as Q&A pairs.
```

---

### 20. Cross-Post Planner
Suggest the best 5 subreddits to cross-post a given post to with appropriate flairs.

```
Given this post [paste post], suggest the best 5 subreddits to cross-post it to. For each subreddit: name, reason it fits, recommended flair, and any subreddit-specific formatting rules to follow (title length limits, required disclosures, banned topics). Sort by expected engagement potential. Return as a numbered list.
```

---

## Category 5: CT / Twitter Content

### 21. Daily Alpha Post
Pull today's top crypto signal and write a tweet in Jack Butcher style.

```
Pull today's most significant crypto signal — choose from: Fear & Greed index move, BTC funding rate spike, or largest whale transaction. Write one tweet about it in Jack Butcher style: 10 words max, all lowercase, contrast pair preferred (X when Y, not X but Y). No hashtags. No emoji. Lead with the data point, end with the implication.
```

---

### 22. Thread Drafter
Write a 5-tweet thread about a given topic in Jack Butcher style.

```
Write a 5-tweet thread about [topic] in Jack Butcher style. Rules: tweet 1 hooks with a single data point or contrast, no context needed; tweets 2-4 each make one specific point with supporting data; tweet 5 links to the tool or resource. Each tweet under 240 characters. All lowercase. No hashtags. No filler. Return each tweet numbered and separated by a line break.
```

---

### 23. Reply Finder
Search Twitter for posts about Polymarket, liquidations, or whale wallets with 50-500 replies in the last 6h.

```
Search Twitter for posts about Polymarket, crypto liquidations, or whale wallet movements posted in the last 6 hours with between 50 and 500 replies. List the top 5 by reply count: tweet text (first 100 chars), author, reply count, like count, and a one-line take on why this is an engagement opportunity. Sort by reply count descending.
```

---

### 24. First Reply Generator
Write a reply to a given tweet that adds a data point or contrarian angle.

```
Given this tweet [paste tweet], write a reply that adds a data point, a contrarian angle, or a specific example that the original tweet missed. Goal: be the first substantive reply for top visibility. Rules: under 240 characters, no sycophancy, no "great point", add something new, lowercase preferred. Return 3 options ranked by likely engagement.
```

---

### 25. Weekly Performance Post
Summarize the week's signals and write a single tweet showing track record.

```
Summarize this week's signals from my crypto tools: Fear & Greed range (high/low/close), key liquidation events (price and size), Polymarket markets that resolved (and whether the signal was correct). Write one tweet showing the track record in Jack Butcher style. Format: metric 1 | metric 2 | metric 3, then one-line conclusion. Under 240 characters. No hashtags.
```

---

## Category 6: Portfolio & Revenue Tracking

### 26. USDC Payment Checker
Check if any USDC has been received at a Solana address in the last 24h.

```
Check if any USDC has been received at Solana address GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv in the last 24 hours. Use the Solana blockchain explorer or Helius API. Return: total USDC received, number of transactions, sender addresses (abbreviated), and timestamps. If nothing received, say "no payments in 24h".
```

---

### 27. Revenue Summary
Read all PROJECT.md files in the workspace and summarize status and blockers.

```
Read all PROJECT.md files in workspace/projects/. For each project: name, current status (active/stalled/launched), estimated monthly revenue potential, and the single biggest blocker. Then give me a total: sum of potential monthly revenue across all projects, number of active vs stalled projects, and the top 3 blockers to fix this week. Return as a structured summary.
```

---

### 28. BTC Price Context
Get current BTC price with 24h change and 30-day range context.

```
Get the current BTC price, 24-hour change in USD and percentage, and the 30-day high and low. Calculate where current price sits within the 30-day range as a percentile (0% = at the low, 100% = at the high). Give me one sentence: are we at the top, middle, or bottom of the current range, and what does that suggest about near-term risk/reward.
```

---

### 29. Portfolio Heat Check
Check current prices against entry prices and calculate unrealized PnL.

```
Given these positions [paste in format: ASSET | ENTRY PRICE | QUANTITY | DIRECTION (long/short)], fetch current prices and calculate: current value, unrealized PnL in USD, unrealized PnL as percentage, and whether the position is up or down. Sort by unrealized PnL descending. Return a table with a total portfolio PnL at the bottom.
```

---

### 30. Weekly Review Prompt
Run a full weekly review across all tracked metrics.

```
Run my full weekly review. Pull and summarize: 1) GitHub stars gained this week across github.com/capitalflow93 repos, 2) Reddit karma change on u/capitalflow93, 3) Twitter follower count change, 4) Number of OpenClaw skills published this week, 5) USDC received at GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv this week, 6) Open blockers from last week's review (if available), 7) Top 3 priorities for next week based on gaps. Return as a structured weekly report.
```
