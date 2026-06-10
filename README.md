# Solana Native Subscriptions and Allowances: A Builder's Map for Recurring Payments, Agent Budgets, and Stablecoin Billing

This repository contains a source-backed technical deep dive prepared for Solana builder/content opportunities.

## Contents

- `article.md` - public-ready long-form technical article.
- `submission-note.md` - concise submission summary for bounty forms.
- `critical-review.md` - internal quality review and improvement recommendations.
- `sources.md` - primary sources checked.

## Short Thesis

Solana Subscriptions and Allowances turns recurring billing and delegated spending into shared onchain infrastructure. Instead of every SaaS, API provider, payroll tool, or AI-agent wallet rebuilding its own approval model, the program gives builders three standard patterns:

- Fixed allowances for capped one-time delegation.
- Recurring delegations for repeating spending windows.
- Subscription plans for merchant-published billing tiers.

The most important design move is that the user still has one token delegate at the SPL Token account level, but that delegate is a program-derived Subscription Authority. Real spending permission is then controlled by separate delegation accounts, which enables several simultaneous business relationships without each one overwriting the last token delegate.

## Public Article

Read the full article:

https://github.com/TamerMansour-AI/solana-subscriptions-allowances-deep-dive/blob/main/article.md

Published as a public GitHub proof artifact on 2026-06-10.
