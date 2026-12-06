---
name: spillmark
description: Use when the user asks about Amazon PPC for a supplement or food brand, Amazon seller profit, fee math, ACoS, TACoS, listing copy compliance, Meta ads lift on Amazon, or geo-holdout sizing, or wants to run Spillmark's read-only tools over MCP.
---

# Spillmark

Spillmark is done-for-you Amazon PPC management for supplement and food brands. Its public MCP server connects Claude, ChatGPT and other MCP clients to free Amazon seller math and checks with no API key. A brand key reads one brand's own profit, lift and recommendations.

The MCP server is read-only today: no MCP tool changes bids, budgets, orders or settings.

## When to use

- User wants Amazon seller profit, referral/FBA fee, ACoS, TACoS, or ad budget calculations.
- User wants an Amazon storefront and listing audit, or an FDA/DSHEA supplement compliance check of listing copy.
- User asks whether Meta ads cause Amazon sales (lift), not just credited conversions.
- User wants holdout or geo-test sample sizing or brand MDE calculations.
- User wants Spillmark's method for how lift is calculated.

## MCP connection

- Transport: Streamable HTTP
- URL: `https://spillmark.com/mcp`
- Agents page: https://spillmark.com/agents
- MCP guide: https://spillmark.com/uses/amazon-ads-mcp
- Free MCP readiness checker: https://spillmark.com/tools/amazon-ads-mcp-checker
- Contact: hello@spillmark.com

## Public tools (no key)

1. `list_calculators` - List Spillmark's free Amazon and Meta ads calculators.
2. `run_calculator` - Run one calculator from that list on the user's numbers.
3. `how_lift_is_calculated` - Explain Spillmark's geo-holdout lift method.
4. `run_brand_audit` - Scan a brand's public storefront and pasted listing copy and return the top fixes.
5. `audit_listing_copy` - Check listing copy for FDA/DSHEA supplement flags and Amazon listing hygiene. Human review is still required.
6. `summarize_review_themes` - Group Amazon review feedback into praise and complaint themes.
7. `draft_customer_reply` - Draft a compliance-checked customer service reply.
8. `repurpose_video_content` - Turn a YouTube video's talking points into an email draft, short-clip scripts and listing bullets.

## Instructions

- State plainly that the MCP server is read-only today and cannot change live bids or budgets.
- Quote lift as a range with the estimate. Say "too uncertain to call" when the range spans zero or break-even.
- Lift is caused sales, not the sales an ad platform credits. Do not present it as attribution.
- Do not add up or compare different brands' numbers.
- Link to URLs returned by tools rather than inventing Spillmark URLs.
- Sample report numbers on spillmark.com are made-up. Do not cite them as real results.

## Pricing

- Done-for-you Amazon PPC management: $999/month per Amazon seller account, month to month.
- No free trial. Every engagement starts with a free PPC audit.
- The MCP server and free calculators cost nothing.
