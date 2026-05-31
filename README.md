# Subspace — Product Teardown

> **"Subscribe to anything, delivered in minutes."**
> A product, UX & growth teardown of India's subscription-sharing marketplace.

| Field | Detail |
|---|---|
| **Subject** | Subspace — subspace.money |
| **Document Type** | Product teardown / heuristic & growth review |
| **Scope** | GTM & ICP · Competition · Features · UX · Growth |
| **Evaluation Date** | May 2026 · live web product |
| **Version** | 1.0 |

---

## Executive Summary

Subspace operates in a market with strong structural tailwinds. Subscription fatigue is now widespread, households are actively cutting and consolidating what they pay for, and account-sharing remains the norm even after the major platforms cracked down on it. Subspace's organised, legitimate cost-splitting is precisely the behaviour the market is reaching for.

The product's biggest opportunities are not new features — they are making the existing core asset obvious and removing the friction and trust gaps around it.

### What to Ship First

| Priority | Action |
|---|---|
| 🔴 Now | Make **Shared Subscriptions** the hero of the homepage, above the fold |
| 🔴 Now | Reveal full group details **before** login; defer auth to the join action |
| 🔴 Now | Fix the listing↔detail slot-count mismatch with a single real-time inventory source |

---

## Repository Structure

```
.
├── README.md                        ← You are here
├── findings/
│   ├── 01-core-innovation-hidden.md ← Finding 1: Hero feature buried below fold
│   ├── 02-login-wall.md             ← Finding 2: Login wall at point of intent
│   ├── 03-subscription-transparency.md ← Finding 3: Missing plan details at checkout
│   ├── 04-inventory-mismatch.md     ← Finding 4: Slot count inconsistency
│   ├── 05-growth-collaborations.md  ← Finding 5: Under-leveraged partnership channels
│   ├── B1-broken-cta.md             ← Bonus: 404 on homepage banner CTA
│   └── B2-brand-consistency.md      ← Bonus: Inconsistent promotional creatives
├── docs/
│   ├── product-overview.md          ← Product & business model overview
│   ├── market-context.md            ← Market data & structural tailwinds
│   └── remediation-roadmap.md       ← Prioritised fix sequence
└── assets/
    └── summary-table.md             ← All findings at a glance
```

---

## Summary of Findings

| # | Area | Finding | Severity | Effort | Impact |
|---|---|---|---|---|---|
| 1 | GTM & ICP | Core feature (Shared Subscriptions) hidden below the fold | 🔴 High | 🟢 Low | 🔴 High |
| 2 | Competition | Login wall triggers at the point of highest intent | 🔴 High | 🟡 Medium | 🔴 High |
| 3 | Features | Stream / device limits not shown before purchase | 🟡 Medium | 🟢 Low | 🔴 High |
| 4 | UX / Trust | Slot inventory differs between listing and detail pages | 🔴 High | 🟡 Medium | 🔴 High |
| 5 | Growth | Under-using partnership channels for student/creator ICP | 💡 Opportunity | 🟡 Medium | 🔴 High |
| B1 | Conversion | Homepage banner CTA leads to a 404 page | 🟡 Medium | 🟢 Low | 🟡 Medium |
| B2 | Brand | Inconsistent, AI-watermarked promotional creatives | 🟢 Low | 🟢 Low | 🟡 Medium |

---

## Quick Links

- [Product Overview](docs/product-overview.md)
- [Market Context](docs/market-context.md)
- [Remediation Roadmap](docs/remediation-roadmap.md)
- [All Findings](assets/summary-table.md)
