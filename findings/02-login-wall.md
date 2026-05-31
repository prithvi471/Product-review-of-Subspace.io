# Finding 2 · Competition — Login Wall at the Point of Intent

| Lens | Severity | Effort | Impact |
|---|---|---|---|
| Competition | 🔴 High | 🟡 Medium | 🔴 High |

---

## Observed

Users can freely browse groups, but tapping **"Join Group"** immediately triggers a phone / WhatsApp login modal before any group detail is shown.

## Problem

Friction lands at the exact moment of highest purchase intent. Forcing authentication before value is confirmed is a classic conversion leak — and competitors that reveal details first will simply feel lighter to use.

The user's mental model at this point is: *"I'm curious, let me see what I'm getting into."* The product's response is: *"Give me your phone number first."* This mismatch causes drop-off before the user has any stake in completing the flow.

## Recommendation

Show full group details **(price per slot, seats left, admin, terms)** before requiring login. Defer authentication to the final commit step, once the user has decided to join.

### Concrete changes
- Make the group detail page fully public (no auth gate)
- Move the login / OTP step to just before the payment confirmation
- Consider a "preview" state that shows all group info with a single sticky CTA: "Join this group →" that triggers auth only on tap

## Competitive Benchmark

Any marketplace that defers auth to checkout (e.g., most e-commerce flows) will feel lower-friction than Subspace's current approach. Given that Subspace's ICP (students, price-conscious consumers) is highly comparison-shopping, reducing perceived effort is a meaningful differentiator.
