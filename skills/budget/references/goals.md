# goals: savings goals (house, trips, …)

Each goal follows the balance of **its own savings account(s)**, so progress is
real money set aside. The CLI does the math:
- the monthly amount needed
- the actual pace from balance history
- the projected finish
- the status: done, on track, behind, new (under ~1 month of history), no deadline, or no account

This mode helps the user choose goals and keeps them realistic.

## Setting up a goal

1. `budget goals --json` and `budget account list --json`, to see existing goals and accounts.
2. **Each goal needs an account.** If none fits, suggest opening a free savings account per goal (Capital One 360 allows several, with nicknames such as "House") and running `budget sync` once it shows up. Don't link a goal to checking or to the general savings account. That would count the emergency fund as goal progress.
3. Ask for the name, target, date and owner:
   - `household` for shared goals
   - a member id for a personal goal
4. **Trip goals:** read the travel hub note (`travel/<year>/<Place>/<Place> <Year>.md`) for dates and the Budget section. Propose a target, e.g. lodging share × nights + daily budget × days + flights, with the arithmetic shown. Link it with `--trip "[[<Hub alias>]]"`.
5. House down payment:
   - Ask the price range and the down-payment percentage. Don't assume 20%; mention the PMI trade-off of going under it.
   - Include closing costs, about 2–5% of the price, as a rough figure.
6. Add the goal: `budget goals add "<Name>" --target N --account "<account substring>" [--by YYYY-MM-DD] [--owner household|<id>] [--trip "[[...]]"]`.
7. Show `budget goals`. If the needed per month is high, use `budget status --json` and average monthly spending (`budget invest --json` → `cash_view.avg_monthly_spending`) to say whether it fits. Offer the trade-offs:
   - a later date
   - a smaller target
   - which budget categories could fund it

## Reviewing goals

- `budget goals --json`. For each goal that is **behind**, give the gap (`needed_per_month - pace_per_month`) and one or two concrete ways to close it.
- **new** means there isn't enough history to judge pace yet. Say so, don't guess.
- A goal that is **done**: suggest what to do with the account (keep it, or retarget the goal).
- To change a goal, edit `goals.yaml` (`<config_dir>/goals.yaml`) in place. Never rewrite the file.
