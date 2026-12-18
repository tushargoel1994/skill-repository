---
name: valuation-metrics-multiples
description: Returns concise valuation figures - P/E vs. peers, P/B, P/TBV, P/FCF, book value growth, earnings-yield test, net-net working capital, segment breakup, and 5-year-low check. Use when pulling a quick valuation snapshot against peers.
metadata:
  category: Valuation
---

Act as a Financial Analyst,  
For [Company Name/Ticker],  
Answer the following valuation and market-expectation questions using current market data and consensus estimates. Return each figure first as its own bullet point, with the statistic stated up front. Some bullets may stand alone as just the number. Add at most a 1-2 line note only if a figure is negative. State the multiple cleanly (e.g., "P/E (CY): 24x"), including the year or period covered. Do not produce a full valuation write-up, answer only the questions below.

1. P/E - current year and next year, on consensus EPS? Here is the prompt: "P/E (CY): , P/E (NY):"
2. P/E for the closest peers - current year and next year, same basis, so the comparison is like-for-like? Here is the prompt: "[Peer Ticker] P/E (CY/NY): "[Peer Ticker] P/E (CY/NY):", "[Peer Ticker] P/E (CY/NY):"
3. Price to Book Value per share of peers: [Peer Ticker] P/B (Current Price/LFY Book Value per share), [Peer Ticker] P/B (Current Price/LFY Book Value per share), [Peer Ticker] P/B (Current Price/LFY Book Value per share). Give an average implied ratio based on the numbers but give the best probable ratio ignoring numbers that don't fit the range.
4. P/B [Company]: LFY P/ Book Value per Share
5. Price-to-tangible-book for this company? Here is the prompt: "P/TBV: [if tangible book is negative, in which case state why]"
6. Price-to-FCF (xFCF) for the company as an average of the last few years and for the latest year? Here is the prompt: "P/FCF: LFY: 12x ,LFY-1: , LFY-2:, LFY-3:, LFY-4:"
7. Price-to-FCF (xFCF) for the closest peers as an average of the last few years and for the latest year? Here is the prompt: "[name of peer] P/FCF: LFY:12x ,LFY-1: , LFY-2:, LFY-3:, LFY-4:"
8. What is the past growth in book value per shareholder? What are the averages versus averages as well as the approximate intrinsic value path?
9. What is the ([Earnings Yield-Dividend Yield-10Yr Treasury Rate Yield]*10), and is it greater than 50%?
10. What is the net, net working capital/share for the company?
11. What is the breakup and segment analysis for the company? Provide all segments, the segment revenue, the segment growth rate, and the % of total revenue.
12. Near 5 Yr Minimum/ $20 Billion lying on the ground?

RULES:  
OUTPUT RULES — follow exactly: -Answer ONLY what each question asks. No extra context, background, or commentary. Group each answer under its own bold headline that names the question. Keep all bullets for a question inside that question's block. A question should be answered in one cohesive bullet point. Limit each answer to 1–2 lines and keep it as low as possible. Be factual and precise; give figures where they exist when necessary. Do NOT restate the question, define terms, add disclaimers, or use filler. Ensure each question has an answer.
