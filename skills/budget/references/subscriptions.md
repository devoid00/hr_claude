# subscriptions: audit recurring charges

## 1. Gather
- `budget recurring --json --all`. Fields: `cadence`, `typical_amount`, `last_amount`, `prev_amount`, `last_date`, `next_expected`, `status`, `fixed`, `monthly_cost`.
- Look for recurring-looking charges the detector may have missed, such as annual renewals with only one occurrence so far. Query the Subscriptions category over all history:
  ```
  budget sql "SELECT merchant, COUNT(*) n, MIN(date) first, MAX(date) last, ROUND(AVG(-amount),2) avg
              FROM transactions WHERE category='Subscriptions' GROUP BY merchant ORDER BY last DESC" --json
  ```

## 2. Analyze
Group the findings:

| Group | What to flag |
|---|---|
| **Fixed subscriptions** (`fixed: true`) | **Price increases:** `last_amount > prev_amount`; give the change per year. **Overlaps:** several streaming, music or cloud-storage services. **Annual renewals** with `next_expected` in the next 45 days. |
| **Variable bills** (`fixed: false`: utilities, phone) | Unusual jumps vs `typical_amount`. These aren't cancellable, so only mention changes. |
| **Late / inactive** | A charge that stopped. Possibly cancelled (good, confirm it) or a card change (warn: it may fail and incur a late fee). |
| **Totals** | Total per month and per year across active fixed subscriptions. |

## 3. Discuss
- **Ask which subscriptions the user still uses.** Show one AskUserQuestion with the fixed subscriptions as multi-select options (up to 4 per question; split across questions if needed), framed as "which do you still use?". Only the user knows usage.
- **For keep-or-cancel candidates,** give the annual saving.
- **Cancellation steps:** give them only if asked. A web search may contain the service's name and nothing else from the user's data.
- **Never try to cancel anything yourself.**

## 4. Record (offer)
Offer to save the audit as `projects/financial-planning/Subscriptions Audit <YYYY-MM>.md`:
- frontmatter: `type: finance-audit`, `tags: [finance, subscriptions]`, `created`, `updated`
- a table: service, cadence, $/mo, $/yr, decision (keep/cancel/review), notes
- a `- [ ]` checklist for each cancellation the user decided on

Link it from the hub, `Financial Planning.md`, under a `## Audits` heading (create it if missing).
