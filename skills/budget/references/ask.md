# ask: answer questions about spending

Answer with numbers from the user's own data, using read-only SQL.

## Schema

```
transactions(id, account_id, date TEXT 'YYYY-MM-DD', posted INT epoch (0 while pending),
             amount REAL (<0 = money out), description TEXT (raw bank text), payee, memo,
             merchant TEXT (normalized), pending INT 0/1, category TEXT (NULL = uncategorized),
             category_source TEXT rule|merchant|manual|match, first_seen INT epoch,
             internal INT 0/1 (money moving between household members))
accounts(id, org, name, currency, balance, available_balance, balance_date, updated_at,
         owner TEXT (member id or 'joint'), kind checking|savings|credit|investment|retirement|hsa|loan|other,
         source simplefin|manual, locked 0/1)
balance_history(account_id, date, balance)          -- one row per account per day
holdings(account_id, date, symbol, description, shares, market_value, cost_basis)  -- daily snapshot
recurring(merchant, cadence weekly|biweekly|monthly|quarterly|annual, interval_days, typical_amount,
          last_amount, prev_amount, last_date, next_expected, occurrences, category,
          status active|late|inactive, fixed 0/1, first_detected, updated_at)
merchant_map(merchant, category, created_at)
```

## Recipes

Spending in a period, by category:
```sql
SELECT COALESCE(category,'Uncategorized') category, ROUND(-SUM(amount),2) spent
FROM transactions
WHERE date BETWEEN '2026-10-01' AND '2026-10-31'
  AND COALESCE(category,'') NOT IN ('Income','Transfer','Credit Card Payment','Investment')
GROUP BY 1 ORDER BY spent DESC
```
- **Merchant:** `WHERE merchant LIKE '%uber%' OR description LIKE '%UBER%'`. Check both, because the normalized name can differ from the raw text.
- **Monthly trend:** `GROUP BY strftime('%Y-%m', date)`.
- **Weekly trend:** `GROUP BY strftime('%Y-W%W', date)`.
- **Income:** `WHERE category = 'Income'`, summing positive `amount`.
- **Net worth over time:** sum `balance_history` per date. Credit cards are negative.
- **One person:** join `accounts` and filter on `owner`, or use `budget txns --member <id>`.
- **Coverage:** `SELECT MIN(date), MAX(date) FROM transactions`. Always check it before answering "since when" or "all time" questions; history only goes back to the first sync (usually 90 days).

Run each query with `budget sql "<query>" --json`.

## Answering
- **Lead with the answer.** One sentence with the number, then a small table if there's a breakdown.
- **Say what's excluded.** Example: "excludes transfers and card payments; 3 uncategorized charges may belong here."
- **Watch for ambiguity:**
  - "Uber" can mean rides (Transportation) or Uber Eats (Dining). Split them unless told otherwise.
  - "This month" means month to date.
- **Charts:** if a trend over time would be clearer as a chart and a chart tool is available (e.g. `mcp__easel__chart`), use it. Otherwise use a table.
- **Show the SQL** only if the user asks or the result is surprising.
- **No data before the first sync.** Say so rather than extrapolating.
