# weekly: explain the week

`budget report` writes a numbers-only note (`<weekly_notes_dir>/<YYYY-Www>.md`).
This mode adds an `## Analysis` section: what happened, why, and what (if
anything) to do about it.

## The analysis section

```markdown
## Analysis
- **<One-line headline: the single most important thing about this week.>**
- <Driver: which categories/merchants made this week different from a typical week, with $ and the comparison.>
- <Budget risk: any category on track to go over, with projected vs limit and what's left per remaining week/day.>
- <Recurring: new subscriptions, price increases, missing charges, renewals coming up. Omit if nothing.>
- <One concrete suggestion, or "Nothing to change this week.">
```

Rules:
- **3–6 bullets, under ~150 words.** No restating the summary table: interpret it.
- **Use only numbers you can derive from the data.** Compare against the typical week, meaning the median of the prior weeks in `spending_by_week`, not just last week. Don't invent merchants, causes or amounts.
- **"What's left" math:** `(limit - spent) / days_left_in_month`, expressed per day or per week, whichever reads more naturally.
- **Ignore what's ordinary:** rent and other big recurring bills landing in their usual week are not news. Mention them only if they changed.
- **Price increases** apply only to `fixed: true` recurring charges. For variable bills (`fixed: false`: utilities, phone, usage-based internet), a change within normal variation isn't news. Mention it only if it's well outside the recent range.
- **Uncategorized:** if uncategorized spending is large enough to distort the picture (over about 10% of the week), say so and suggest `/hr:budget review`.
- **Tone:** factual and calm. No moralizing, no exclamation marks, no emoji.

## Headless (`weekly --stdin`)

Called by `budget report --analyze` (or the Sunday job when `report.claude_analysis` is on). Stdin is JSON:

| Key | Contents |
|---|---|
| `as_of` | date of the report |
| `budgets_monthly` | `{category: limit}` |
| `non_spending_categories` | excluded from spending |
| `weekly_note` | the generated note's markdown, including its frontmatter |
| `spending_by_week` | the last 8 weeks, oldest first: `[{week_start, by_category: {cat: $}}]`; the last entry is the current, possibly partial, week |
| `this_week_transactions` | `[{date, merchant, amount, category, pending}]` |
| `recurring` | active and late recurring charges, with `cadence`, `typical_amount`, `last_amount`, `prev_amount`, `next_expected`, `status`, `fixed`, `monthly_cost` |

Output **only** the `## Analysis` section in the format above:
- nothing before it, no code fences, no closing remarks
- no tool calls and no questions

The caller inserts it into the note after `## Summary`.

## Interactive

1. Run `budget info`, then decide which week. Default: the current week if today is Fri–Sun, otherwise the previous week (pass `--date` with any day in it).
2. Make sure the note exists and is fresh: `budget report --no-push [--date D] --no-analyze`. This regenerates the numbers but not the analysis.
3. Gather what the headless mode would get:
   - `budget status --json [--date D]`
   - `budget recurring --json`
   - `budget txns --json --days 10`
   - per-week category totals for the last 8 weeks:
     ```
     budget sql "SELECT strftime('%Y-W%W', date) wk, COALESCE(category,'Uncategorized') cat, ROUND(-SUM(amount),2) spent
                 FROM transactions WHERE date >= date('now','-63 days')
                 AND COALESCE(category,'') NOT IN ('Income','Transfer','Credit Card Payment','Investment')
                 GROUP BY wk, cat ORDER BY wk" --json
     ```
4. Write the `## Analysis` section into the note with Edit: right after the `## Summary` section, replacing an existing `## Analysis` if there is one.
5. In chat, give the headline plus anything that needs a decision, such as a category to rebalance or a price increase to accept or cancel. Offer the follow-ups that fit: **tune** if a budget is consistently wrong, **subscriptions** if recurring charges changed, **review** if many are uncategorized.
6. If the user wants this every week automatically, they set `report.claude_analysis: true` in `config.yaml`. Offer to make the edit.
