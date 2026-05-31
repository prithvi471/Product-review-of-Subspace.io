# Bonus Finding B1 · Conversion — Broken Banner CTA → 404

| Lens | Severity | Effort | Impact |
|---|---|---|---|
| Conversion | 🟡 Medium | 🟢 Low | 🟡 Medium |

---

## Observed

At least one promotional homepage banner carries a primary CTA that resolves to a **"Page Not Found" (404)** screen.

## Problem

A dead link at the point of interest creates both a trust hit and a direct conversion loss — the user came to act and instead hit a wall. For first-time visitors, this reads as a poorly maintained product, which undermines confidence in the platform's reliability for recurring financial transactions.

## Recommendation

1. **Immediate**: Audit every banner and CTA destination on the homepage
2. **Short-term**: Redirect retired campaign URLs to the nearest live equivalent (e.g., homepage or category page)
3. **Process**: Add "banner ships only with a working destination" as a release checklist item
4. **Monitoring**: Set up uptime/link monitoring for all homepage CTAs so 404s are caught before users do

## Effort Note

This is a **Low effort** fix — broken links are a config or redirect change. The process fix (release checklist, link monitoring) takes slightly longer but pays dividends on every future campaign. Tools like Dead Link Checker or a simple Playwright/Puppeteer script can automate this check in CI.
