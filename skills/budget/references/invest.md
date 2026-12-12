# invest: monthly investment and retirement review

`budget monthly` (the scheduled job on the 1st) writes a numbers-only note to
`investments/<YYYY-MM>.md`:
- allocation vs target
- accounts and holdings
- fees
- the emergency fund
- a retirement projection
- goals

This mode adds a `## Review` section: what the numbers mean and what, if anything, to change.

**Hard limits:**
- **Never place, schedule or automate a trade or transfer.** Suggest them; the user decides and does it.
- **You are not a fiduciary.** Give options with trade-offs, not a single instruction. Don't predict markets or recommend individual stocks.
- **Fees and fund facts from your own knowledge are approximate.** Say so, and suggest checking the fund page before acting on a fee difference.

## The review section

```markdown
## Review
- **<Headline: the single most useful thing this month.>**
- <Allocation: drift vs target in points and dollars; how to close it with new contributions first, selling only if far off.>
- <Concentration / overlap: a holding over ~25%, or funds that duplicate each other. Omit if fine.>
- <Fees: any fund noticeably pricier than a like-for-like alternative, with the yearly $ difference. Omit if fine.>
- <Cash: emergency-fund months vs target; idle checking that could move to savings or a goal. Omit if fine.>
- <Retirement / goals: on track or not, and the monthly amount that would change that.>
- <Unclassified tickers: proposed securities.yaml entries for the user to confirm. Omit if none.>
```

**Rules:**
- **4–7 bullets, under ~200 words.** Interpret the tables; don't repeat them.
- **Use only numbers in the payload, plus well-known fund facts** such as asset class or an approximate expense ratio, marked as approximate.
- **Taxes:** selling in a `taxable` account can realize gains; rebalancing inside `tax-advantaged` accounts (401(k), IRA, HSA) doesn't. Prefer moves in tax-advantaged accounts, or with new money.
- **Drift:** a class within `rebalance_band` points of target is fine; don't suggest action for it.
- **No target allocation set:**
  - Describe the current mix in plain words (e.g. "about 90% stocks, 10% bonds").
  - Note what that mix typically suits, given `years_to_retirement` if known.
  - Say the user can set a target in an interactive `/hr:budget invest`. Don't invent one.
- **Month over month:** if `previous_review` is present, follow up on what it suggested. Was it done, as seen in the numbers?
- **Retirement projection:**
  - Real-return range only. Say it's a rough guide.
  - If retirement isn't configured, say which settings would enable it.
- **Tone:** plain and calm. No hype, no fear, no emoji.

## Headless (`invest --stdin`)

Called by `budget monthly` when `investing.monthly_review` is on. Stdin is JSON:

| Key | Contents |
|---|---|
| `as_of` | date |
| `portfolio` | everything below |
| `portfolio.total`, `taxable_value`, `tax_advantaged_value` | dollars |
| `portfolio.accounts` | `[{name, owner, kind, value, cost_basis, tax, holdings, source}]`; `source: manual` balances are entered by hand and may be stale |
| `portfolio.positions` | `[{symbol, name, asset_class, value, pct, cost_basis, gain, expense_ratio, accounts}]`. `CASH` is uninvested cash; `[Account name]` is a balance with no holdings breakdown |
| `portfolio.by_class`, `target`, `drift` (points), `rebalance` ($ to add + / trim −) | allocation |
| `portfolio.weighted_expense_ratio`, `annual_fees` | fees |
| `portfolio.unclassified` | tickers missing from securities.yaml |
| `portfolio.month_change` | 30-day change; includes contributions, so it is **not** a return |
| `portfolio.cash_view` | checking, unassigned savings, `savings_in_goals`, `avg_monthly_spending`, `emergency_fund_months`, `emergency_target_months`, `idle_checking` |
| `portfolio.retirement` | `configured`, age, `years_to_retirement`, `monthly_saving_incl_match`, `projected_real_dollars` at 4% and 6%, `target_at_4pct_rule`; or `missing` |
| `settings` | `target_allocation`, `birth_year`, `retirement_age`, contribution, match, `risk_notes`, `rebalance_band`, … |
| `goals` | savings goals with status |
| `monthly_note` | the generated note |
| `previous_review` | last month's `## Review` text, or null |

Output **only** the `## Review` section:
- nothing before it, no code fences
- no tool calls and no questions

## Interactive

1. Run `budget info`, then `budget invest --json`. If there are no portfolio accounts:
   - point to `budget sync`
   - for a 401(k) SimpleFIN can't reach: `budget account add "<name>" --kind retirement --balance N`, then `budget account holdings "<name>" FXAIX=... FXNAX=...` from the latest statement
2. **First run:** settings are empty. Ask with AskUserQuestion, at most 4 questions per call:
   - birth year and retirement age
   - monthly contribution and employer match
   - risk comfort and anything the plan should know (`risk_notes`), e.g. a planned home purchase or job stability
   - target allocation. Propose 2–3 options with the trade-off of each, e.g. 90/10, 80/20 or 70/30 stocks to bonds, with a US/international split. Recommend the one that fits their horizon and the stated risk notes.

   Save each answer with `budget invest set <key> <value>`, e.g.:
   - `budget invest set target_allocation us_stock=60,intl_stock=30,bonds=10`
   - `budget invest set birth_year 1995`

   `risk_notes` takes a quoted string.
3. **Unclassified tickers:** propose `class`, `sub`, `name` and an approximate `expense_ratio` for each, and confirm with the user. Then add them under `securities:` in the user's `securities.yaml` (`<config_dir>/securities.yaml`; create it with a `securities:` key if missing). Edit; don't rewrite.
4. Make sure the note exists: `budget monthly --no-review --no-push --no-sync`.
5. Write the `## Review` section, using the same format and rules as headless, into `investments/<YYYY-MM>.md` right after `## Summary`, replacing an earlier review.
6. In chat:
   - give the headline
   - list any decisions as options, e.g. "Direct the next 3 months of HSA contributions to bonds" vs "sell $X of SPYM in the HSA"
   - offer **goals** if goals are behind or none exist
