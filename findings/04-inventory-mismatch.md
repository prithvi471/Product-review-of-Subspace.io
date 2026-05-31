# Finding 4 · UX — Inventory Mismatch

| Lens | Severity | Effort | Impact |
|---|---|---|---|
| UX / Trust | 🔴 High | 🟡 Medium | 🔴 High |

---

## Observed

The listing card and the group detail page report **different slot availability** for the same group:

| Surface | Shown |
|---|---|
| Listing card | **Slots: 2** |
| Group detail page | **3 slots remaining** |

## Problem

Inconsistent inventory erodes trust on a platform whose entire premise is trusting strangers — and the platform itself — with recurring money.

If the seat count can't be trusted, neither can the transaction. This is not a minor cosmetic bug; on a financial product, **data inconsistency reads as unreliability or deception**, even when it's just a caching or sync issue.

## Root Cause (likely)

The listing card and detail page are probably reading from different data sources — one cached, one live — or the slot count is being computed with different logic (e.g., "purchased" vs "confirmed" states differ between views).

## Recommendation

Drive **every surface** from a single real-time inventory source so the listing, detail and checkout always agree.

### Concrete changes
- Audit all surfaces that display slot/seat counts and confirm they share the same data source
- If caching is necessary for performance, implement cache invalidation on every join/leave event
- Add an integration test that asserts listing count == detail count == checkout count for the same group at the same timestamp
- Consider showing "X slots left" as a live badge (with a brief freshness timestamp) to set user expectations

## Priority Justification

This is rated **High severity** because it directly undermines the trust contract of the product. It should be fixed before any growth or marketing investment — acquiring users only to have them doubt the platform at the first data inconsistency is a leaky bucket.
