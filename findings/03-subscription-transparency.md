# Finding 3 · Features — Subscription Transparency

| Lens | Severity | Effort | Impact |
|---|---|---|---|
| Features | 🟡 Medium | 🟢 Low | 🔴 High |

---

## Observed

Checkout clearly shows **price** and **net payable**, but not the stream count, device limit, or usage terms attached to the shared plan.

## Problem

Users may misunderstand what they are actually buying:
- How many simultaneous streams are included?
- How many devices can be registered?
- What happens if a group admin leaves or the plan is cancelled?
- Are there geographic restrictions?

This information gap drives **post-purchase disputes and refund requests** — costly for support and destructive to trust on a platform built around recurring payments.

## Recommendation

Display stream limits, device limits and clear usage expectations on the **plan and checkout screens**, before payment.

### Concrete changes
- Add a "What's included" summary card to every plan listing (e.g., "Up to 2 streams · 1 device · Netflix Standard")
- Surface key terms inline at checkout — not behind a collapsed accordion
- For shared plans: clearly state what happens on admin departure, payment failure, or plan downgrade

## Effort Note

This is largely a **copy and UI change** — the data likely already exists internally (Subspace knows what plan tier they're using). The work is surfacing it clearly, not acquiring it.
