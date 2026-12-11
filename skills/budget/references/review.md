# review: categorize and teach the categorizer

Goal: fewer uncategorized transactions now **and** fewer next month. Prefer one
good rule over many one-off mappings, but never a rule that catches the wrong
merchants.

## 1. Gather
- `budget info`: categories, uncategorized count, rules file path.
- Uncategorized merchants, grouped:
  ```
  budget sql "SELECT merchant, COUNT(*) n, ROUND(SUM(amount),2) total, MAX(description) example, MAX(date) last
              FROM transactions WHERE category IS NULL GROUP BY merchant ORDER BY ABS(SUM(amount)) DESC" --json
  ```
- Also look for **likely mis-categorizations**. Check both, if any exist:
  - merchants whose rule-assigned category looks wrong for the name
  - large `Other` / `Shopping` buckets
  ```
  budget sql "SELECT category, merchant, COUNT(*) n, ROUND(-SUM(amount),2) spent FROM transactions
              WHERE category_source='rule' GROUP BY category, merchant ORDER BY category, spent DESC" --json
  ```
- Read `rules.yaml` so you know what already exists. First match wins, so placement matters.

## 2. Propose
Sort every uncategorized merchant into one bucket:

| Bucket | When | Action |
|---|---|---|
| **New rule** | two or more merchants share a pattern (`PIZZA`, `TRATTORIA`), or a chain shows up under varying names (`SHELL OIL 574…`, `SHELL SERVICE`) | regex added to a rule in `rules.yaml` |
| **Mapping** | a one-off local merchant | `budget map` |
| **Ask** | ambiguous: Venmo/Zelle/PayPal person-to-person, Amazon, Costco (groceries vs shopping), checks, cash | AskUserQuestion; don't guess |
| **Override** | one transaction differs from its merchant's usual (e.g. one Amazon order was a gift) | `budget override <id>` |

For each proposed regex, run `budget rule-test "<regex>" --json` and check what it matches:
- **Only intended merchants:** keep it.
- **Merchants that already have another category:** tighten it with `\b` word boundaries, a longer literal or `sign: out`. Or put it lower in the file so the existing rule still wins.
- **Merchants that already have the right category:** fine, harmless.

Show the plan as one compact table (merchant(s) → category → rule/mapping/ask) with the totals involved. Get confirmation; the user can edit lines. Put genuinely ambiguous items in a single AskUserQuestion with up to 4 questions, and offer likely categories as options.

## 3. Apply
- **Rules:** use Edit to add the regex to the matching category's existing rule line (append `|NEW|PATTERNS`), or add a new rule block.
  - Place it before broader rules that would otherwise catch it.
  - In the double-quoted YAML string, escape `\b` as `\\b` and `.` as `\\.`.
  - Then run `budget recategorize`.
- **Mappings:** `budget map "<Merchant>" "<Category>"` for each.
- **New category:** if the user wants a category that isn't in `categories:` in `rules.yaml`, add it there first. Offer a `budgets.yaml` limit only if they want one.
- **Overrides:** `budget override <id> "<Category>"`. Ids come from `budget txns --json --search "<merchant>"`.

## 4. Verify and report
- Run `budget info` again. Report the uncategorized count before and after, and the rules and mappings added.
- Spot-check one new rule with `budget rule-test`.
- If many merchants remain, offer another pass. The tail of one-off tiny merchants can be left alone: they show up as "Uncategorized" in reports, which is fine.
