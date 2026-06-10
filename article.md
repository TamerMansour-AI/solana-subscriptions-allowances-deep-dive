# Solana Native Subscriptions and Allowances: A Builder's Map for Recurring Payments, Agent Budgets, and Stablecoin Billing

Solana now has a shared primitive for something most internet businesses already depend on: recurring payments and bounded delegated spending. The new Subscriptions and Allowances program matters because it moves patterns like SaaS billing, usage-based API access, agent spending limits, payroll pulls, and stablecoin invoice collection from bespoke offchain infrastructure into a reusable onchain authorization layer.

The simple version is this: a user can authorize a third party to pull funds later, but only under terms the user accepted. The technical version is more interesting. The program works around the old "one delegate per token account" constraint by making a Subscription Authority the single token delegate, then enforcing the real business rules through separate delegation accounts.

That turns a token account from "one current delegate, one allowance" into a safer shared base for multiple bounded relationships.

## Why This Was Needed

Recurring payments are not exotic. They are how SaaS products bill customers, how media subscriptions renew, how cloud services invoice usage, and how teams pay contractors. But crypto payment flows have historically been awkward for this pattern.

The usual choices were not great:

- Ask users to manually send every payment.
- Custody user funds, which adds trust and compliance burden.
- Build a custom escrow or subscription program.
- Use a normal token delegate and risk one app overwriting another app's approval.

Solana's token delegate model is useful, but basic. The official delegate documentation says a token account stores one active delegate and one delegated amount at a time, and a new approval replaces the previous one. That is fine for a single approval, but it becomes fragile when a wallet wants to authorize an AI agent, a card program, a SaaS subscription, and a payroll arrangement at the same time.

Subscriptions and Allowances addresses that gap with one shared program.

## The Core Architecture

The program's public repository describes the main pattern clearly:

For each `(user, mint)` pair, the program creates a Subscription Authority PDA. That Subscription Authority becomes the single delegate on the user's token account with a maximum approval. The important guardrail is that the Subscription Authority does not have arbitrary spending power. It can only transfer tokens when a separate Delegation PDA authorizes the transfer.

So the token account still has one delegate, but the business permissions live one layer above it:

```mermaid
flowchart LR
    U[User token account] --> SA[Subscription Authority PDA]
    SA --> FD[Fixed Delegation PDA]
    SA --> RD[Recurring Delegation PDA]
    SA --> SP[Subscription Plan Delegation]
    FD --> X[One capped spend window]
    RD --> Y[Repeating capped spend windows]
    SP --> Z[Merchant billing plan]
```

This is the key design point. The program does not remove the token program's delegate model. It standardizes a higher-level authority system around it.

The repository says the program supports both SPL Token and Token-2022. It also emits onchain events for indexer integration, including events for subscription creation, cancellation, and transfers. That matters because recurring billing is not just a transfer problem. Products need dashboards, support tooling, renewal status, accounting exports, and customer notifications.

## Three Payment Models

Solana's announcement describes three models: fixed allowances, recurring delegations, and subscription plans. They sound similar, but they solve different product problems.

| Model | Best For | How It Works | Main Risk To Design Around |
|---|---|---|---|
| Fixed allowance | AI agents, one-time service budgets, card-style spending windows | User authorizes a delegate to spend up to a fixed total amount before expiry | Users must understand the cap, delegate, and expiry |
| Recurring delegation | Payroll, contractor payments, repeating operating budgets | User authorizes a delegate to pull up to a limit each period, and the cap resets on cadence | Poor UX can make recurring permissions feel invisible |
| Subscription plan | SaaS tiers, API plans, memberships, stablecoin invoices | Merchant publishes fixed terms; subscriber accepts; merchant or puller collects each billing period | Plan immutability needs clear upgrade/sunset handling |

### 1. Fixed Allowances

Fixed allowances are the most natural model for AI agents and bounded automation. A user can authorize an agent to spend up to a defined amount, optionally with an expiration. The agent gets useful autonomy, but not unlimited access.

Example:

- User authorizes an AI research agent to spend up to 25 USDC over 24 hours.
- The agent pays for data APIs or inference calls.
- The authorization expires naturally or ends when the cap is exhausted.

This is more practical than asking the user to approve every individual micro-payment, and safer than giving the agent a hot wallet with a large balance.

### 2. Recurring Delegations

Recurring delegations are useful when the payer wants the rule to be "pull up to X every period." The cap resets each cycle.

This fits:

- Contractor retainers.
- Payroll-like recurring compensation.
- Operating budgets for internal agents.
- Vendor relationships where the payer sets the maximum exposure.

The crucial difference from a merchant subscription is that the terms can be framed around the payer's authorization, not only the merchant's published plan.

### 3. Subscription Plans

Subscription plans fit SaaS and API businesses. A merchant publishes plan terms, users subscribe, and payments can be pulled each billing cycle. The Solana announcement gives examples such as RPC/API billing, stablecoin invoice collection, and tiered subscriptions.

One subtle but important design choice is that billing terms are snapshotted when the user subscribes. If a merchant changes pricing later, the old plan should be sunset and a new one created. That is a strong trust feature: customers do not wake up to silently changed onchain billing terms.

## Why This Matters for pay.sh and Agentic Commerce

The Solana announcement also connects this primitive to pay.sh, Solana's pay-as-you-go layer for APIs. pay.sh lets API providers expose endpoints that users or AI agents can discover, access, and pay for directly, with settlement in stablecoins.

That is already useful for per-request payments. Subscriptions and Allowances adds a second mode: recurring access.

This unlocks a cleaner product model:

1. A provider publishes an API endpoint and a recurring access plan.
2. A user, CLI, or agent accepts the plan.
3. The provider can collect according to the agreed terms.
4. The user's exposure remains bounded by the authorization.

For AI agents, this is especially important. The agent economy cannot scale if every API call needs a human wallet approval. But it also cannot be safe if agents get unbounded spending authority. Fixed and recurring delegations are the middle ground.

## What Builders Can Build Now

### API Billing Without a Traditional Processor

An RPC provider, data API, or inference gateway can publish subscription plans and collect stablecoins directly. This is most attractive when the customer base is already crypto-native or wants stablecoin settlement.

### Agent Spending Budgets

Agent wallets can expose budget controls such as:

- "Spend up to 10 USDC today."
- "Spend up to 100 USDC this month."
- "Use this provider plan until I revoke it."

The agent can operate without interrupting the user every time, while the user keeps a defined risk boundary.

### Stablecoin Invoice Collection

For B2B SaaS and cross-border vendors, stablecoin invoices can move from "please pay this address" to "authorize this recurring pull under these terms." That reduces manual reconciliation and makes invoice state observable onchain.

### Payroll and Contractor Pulls

Recurring delegations can encode repeatable compensation terms. This is not a complete payroll product by itself, but it is a strong primitive for global contractor payments where the payer wants transparent spending caps and cadence.

### Content Micropayments

Publishers can experiment with allowances that draw down per article, report, video, or dataset. This is cleaner than requiring a subscription for every publication and less noisy than forcing a transaction for every view.

## Canadian Relevance

The most obvious Canadian angle is not "put maple leaves on a payments primitive." It is that Canada has many SaaS, AI, fintech, and creator businesses that sell digital services across borders.

Three concrete categories stand out:

- Canadian SaaS companies can offer stablecoin subscription plans to international customers without rebuilding billing logic from scratch.
- Canadian AI and developer-tooling companies can meter API access for agents and CLIs with bounded budgets.
- Canadian freelancers and agencies can use recurring delegations for retainers or milestone-based service relationships, especially when serving global clients.

The primitive is strongest when the customer already wants stablecoin settlement, machine-readable authorization, or onchain auditability. It is weaker when a normal card subscription already solves the problem and the user does not care about crypto-native guarantees.

## Three Concrete Scenarios

The easiest way to evaluate this primitive is to map each use case to the model that creates the least user confusion.

| Scenario | Recommended Model | User Promise | Product Work Required |
|---|---|---|---|
| API marketplace plan | Subscription plan | "Subscribe to this API tier and pay automatically each billing period." | Plan publishing, access control, pull scheduler, failed-payment handling, billing dashboard |
| Autonomous research agent | Fixed allowance or recurring delegation | "Let this agent spend up to a fixed amount, then stop." | Agent wallet policy, provider discovery, spending logs, revoke controls |
| Contractor retainer | Recurring delegation | "Allow this contractor or payment agent to pull up to the agreed cap each period." | Payroll/contract UI, period reset display, accounting export, cancellation flow |

### Scenario 1: API Marketplace Plan

For an API provider, the clean MVP is a hosted plan page:

1. Merchant creates a plan for a stablecoin-denominated tier.
2. Customer subscribes from a wallet.
3. API gateway checks subscription state before serving requests.
4. Puller collects each billing period.
5. Customer can see status and revoke or cancel.

This is a direct fit for pay.sh-style API access. It also gives developers a reason to care: they can sell API access to humans, CLIs, and agents without forcing every call into a separate checkout flow.

### Scenario 2: Agent Budget

For an agent, a fixed allowance is usually safer than a recurring delegation at the start. The first product should make the budget obvious:

```text
Agent: Research helper
Token: USDC
Maximum spend: 25 USDC
Expires: 24 hours
Allowed use: API calls and data retrieval
Revoke: always available
```

That is the mental model users need. They are not "connecting a wallet" in the vague sense. They are granting a bounded operating budget.

### Scenario 3: Contractor Retainer

For contractor payments, recurring delegation is more natural than a merchant subscription plan because the payer can define the maximum exposure. This creates a useful onchain record of payment authority, but the product still needs normal business tooling: invoices, notifications, tax/accounting export, and dispute handling.

## What I Would Build First

The strongest first product is not a full accounting suite. It is a narrow "stablecoin API billing starter" for one provider and one token.

Minimum scope:

- One merchant account.
- One USDC subscription plan.
- One customer subscription flow.
- A pull script that collects only when the period allows it.
- A dashboard showing next pull date, authorized amount, and revoke/cancel path.
- Webhook or database state that an API gateway can check before serving requests.

Why this is the right MVP:

- It demonstrates the subscription-plan model clearly.
- It connects directly to the pay.sh/API-billing narrative.
- It avoids the harder payroll and multi-token compliance surface.
- It produces a demo judges and builders can understand in under two minutes.

If that MVP works, the next version can add fixed allowances for agents:

- User sets a budget.
- Agent consumes paid API endpoints.
- Dashboard shows each spend against the cap.
- Revocation immediately stops future agent spending.

## Tradeoffs and Product Risks

### 1. Approval UX Must Be Excellent

The architecture is safer than giving a delegate unlimited business logic, but the user still signs a meaningful authorization. Wallets and apps need to show:

- Who can pull funds.
- Which token mint is involved.
- Maximum amount.
- Recurrence period, if any.
- Expiry.
- How to revoke.

If users cannot understand the authorization, the primitive will feel like another scary approval screen.

### 2. Pull Automation Still Needs Operators

The onchain program defines authorization and transfer rules. Builders still need operational systems to trigger collections at the right time, handle failures, retry safely, notify users, and update offchain product access.

This is not a weakness. It just means the primitive is infrastructure, not a full billing company.

### 3. Indexing Is Part of the Product

Because subscriptions are ongoing relationships, products need reliable indexing of events and account state. The program emits events for indexers, but each application still needs to decide how to represent billing state to customers and support teams.

### 4. Plan Immutability Is Good, But Requires Plan Lifecycle Design

Immutable subscription terms protect subscribers. They also mean merchants need clear lifecycle tooling:

- Create a new plan for new pricing.
- Sunset old plans.
- Let users migrate.
- Explain what happens to existing subscribers.

### 5. Token-2022 Compatibility Is Not Unlimited

The repository says Token-2022 mints are supported, but configured TransferHook extensions are rejected while inert TransferHooks are allowed. That is a practical compatibility boundary builders need to check before promising support for every token configuration.

## A Practical Builder Checklist

Before integrating Subscriptions and Allowances, a team should answer:

1. Is the product better as a fixed allowance, recurring delegation, or subscription plan?
2. Who initiates the pull and what happens if the pull fails?
3. What does the user see before signing?
4. Where is the revoke path?
5. How are billing events indexed?
6. How are plan changes handled?
7. Which mints and token extensions are supported?
8. What is the maximum user exposure in the worst case?

If a team cannot answer those questions, it is not ready to ship recurring payments.

## Bottom Line

Subscriptions and Allowances is important because it does not try to turn Solana into a traditional billing platform. It gives builders a shared authorization layer for recurring payments and delegated spending, then lets products compete on UX, automation, indexing, pricing, and distribution.

The winning integrations will not simply say "we support subscriptions." They will make the authorization obvious, the revoke path easy, the billing state inspectable, and the user exposure bounded.

For AI agents and API marketplaces, this may become one of the more useful payment primitives on Solana: enough autonomy for software to act, enough constraints for humans to stay safe.

## Sources

- Solana Foundation, "Solana Now Has Native Subscriptions & Allowances": https://solana.com/news/subscriptions-and-allowances
- Solana Foundation subscriptions repository: https://github.com/solana-foundation/subscriptions
- Solana delegate approval docs: https://github.com/solana-foundation/solana-com/blob/main/apps/docs/content/docs/en/tokens/basics/approve-delegate.mdx
- Solana delegate revoke docs: https://github.com/solana-foundation/solana-com/blob/main/apps/docs/content/docs/en/tokens/basics/revoke-delegate.mdx
