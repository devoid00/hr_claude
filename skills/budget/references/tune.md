# tune: propose monthly budgets from real spending

## 1. Gather
- `budget info`: current `budgets_monthly`, `first_date` (how much history exists) and the budgets file path.
- Spending per category per **full** month. Exclude the current partial month and the first month if it's partial:
  ```
  budget sql "SELECT strftime('%Y-%m', date) month, COALESCE(category,'Uncategorized') category,
              ROUND(-SUM(amount),2) spent FROM transactions
              WHERE COALESCE(category,'') NOT IN ('Income','Transfer','Credit Card Payment','Investment')
              AND date < date('now','start of month')
              GROUP BY 1,2 ORDER BY 2,1" --json
  ```
- **If fewer than 2 full months exist,** say the proposal is provisional and base it on what's there, scaled from partial months if needed and labelled as such.
- **If more than 10% of spending is uncategorized,** suggest `/hr:budget review` first. The budgets will be wrong otherwise.

## 2. Propose
For each category with spending or an existing limit:
- **Baseline:** the median of full months. Note the max, and any single big one-off that inflated a month, such as a flight. Those belong in their own category or a sinking fund, not the baseline.
- **Proposed limit:** baseline plus about 5% headroom, rounded up to $10 (under $200) or $25 (above).
  - If the user's current limit is consistently beaten by more than 20%, suggest lowering it.
  - If it's consistently exceeded, suggest raising it, or name the specific merchants that would need to change to keep it.
- **Unbudgeted but steady:** flag categories with no limit and consistent spending as candidates for one.
- **Housing and fixed bills** usually don't need a limit. The recurring tracker already watches them.

Present a table:

| Category | Current | Median | Max | Proposed | Why |
|---|--:|--:|--:|--:|---|

Below the table, show the monthly total of the proposed limits next to median income, if Income data exists. Keep it neutral: show the numbers, don't lecture.

Then get confirmation; the user can adjust individual rows.

## 3. Apply
- Edit only the changed lines under `monthly:` in `budgets.yaml` and keep the comments. Add new categories as new lines. Remove a limit only if the user asked.
- Run `budget status` and show the new month-to-date pace with the new limits.
