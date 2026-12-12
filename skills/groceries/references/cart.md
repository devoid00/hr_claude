# cart: fill the Safeway pickup cart

## 1. What to buy

1. Read `~/Documents/notes/lists/Shopping List.md` and parse the items, applying the checkbox overlay described in SKILL.md.
2. Keep the **unchecked** ones. If the user named specific items (`/hr:groceries cart limes broccoli`), keep only those.
3. Read `~/Documents/notes/lists/Grocery Products.md`, creating it from the template in `products.md` if it's missing.
   - Drop items that match **Staples**, unless the user asked for them.
   - List what was skipped so the user can override.
4. Merge duplicates (the same normalized ingredient from two recipes) by adding their quantities.

## 2. Resolve each item to a purchase

For each item, normalize the name (rules in `products.md`) and look it up in **Safeway picks**.
- **Saved pick:** use its product, size and buy-unit conversion.
- **No pick:** propose a search term and a store quantity. Convert recipe amounts to what the store sells, and round **up**:

| Recipe says | Buy |
|---|---|
| 9 cloves garlic | 1 head (≈10 cloves) |
| 1½ tbsp grated ginger | 1 small root (≈0.25 lb) |
| 2 cups basil leaves | 1 clamshell (≈0.75–1 oz) |
| 2 limes | 2 limes (sold each) |
| 2 large heads broccoli (≈1 lb) | 2 crowns, or ≈2 lb loose |
| juice of 1 lemon | 1 lemon |
| 8 oz mushrooms | 1 × 8 oz package |
| 4 cups cauliflower florets | 1 head, or a 12–16 oz bag of florets |

When unsure, say so; e.g. "1 bunch cilantro: recipes rarely need more".

## 3. Pre-flight (this is the whole `--dry-run`)

Show one table:

| # | Item (from list) | Buy | Pick | Status |
|---|---|---|---|---|
| 1 | 9 cloves garlic | 1 head | Garlic, 1 head (saved) | ready |
| 2 | 2 cup fresh basil | 1 clamshell | — | needs a pick |

Then the skipped staples on one line.

**Budget line:**
- Run `budget status --json` and find `Groceries` (`spent` and `limit`).
- Say "Groceries: $X of $Y spent this month, $Z left." Skip silently if the CLI isn't available.
- Never block on the budget. It's information.

With `--dry-run`, stop here.

## 4. Confirm

- Ask with AskUserQuestion, one call: "Fill the Safeway cart with these N items? I'll stop at the cart; you check out."
  - "Go"
  - "Only the ready ones"
  - "Let me edit first"
- New picks are chosen in the browser (step 5), where real products and prices are visible.

## 5. Browser

1. Load the Chrome tools in one ToolSearch call; see SKILL.md.
2. Run `tabs_context_mcp`, create a new tab and navigate to `https://www.safeway.com/`.
3. **Preflight checks:**
   - **Signed in:** the header shows the account name, not "Sign In". If not signed in, stop and ask the user to sign in in that tab, then continue.
   - **Pickup at the right store:** the header shows "Pickup" with a store. If it's delivery, or no store is set, stop and ask. Don't choose a store yourself.
   - **Existing cart:** open the cart (cart icon) and note what's already there (name and quantity). Don't change any of it.
4. **For each item, one at a time:**
   - **Already in the cart** (same product, or clearly the same ingredient): mark it "already in cart" and skip it.
   - Search with the pick's product name, or the search term for a new item.
   - **Saved pick:** find the result whose name and size match the saved product. If it's missing or out of stock, treat the item as new and mention it.
   - **New item:** read the top results (name, size, price, unit price). Choose the best 3, preferring store brands (Signature SELECT, O Organics, Open Nature) unless the user prefers otherwise, and the size closest to the buy quantity. Ask with AskUserQuestion:
     - the 3 options with their prices
     - "skip"
     - "Other" lets the user describe another product
   - Click **Add**, then set the quantity with the + control until it matches. For weighed produce, set the weight or count the site offers.
   - Confirm the cart badge or the item's control shows the new quantity. Record name, size, quantity and price.
   - **Out of stock / no sensible match / 2–3 failed attempts:** skip with a reason and move on.
   - If any checkout, slot or payment control appears (a pop-up after adding), close it with its × or "Continue shopping". Never confirm it.
5. Navigate to the cart page and leave the tab there.

## 6. Report

In chat:
- **Added:** each item with product, quantity, price and an estimated subtotal for the added items.
- **Skipped:** already in cart, out of stock, no match, or staple, each with its reason.
- **Budget:** subtotal vs what's left in Groceries. If it exceeds what's left, mention it as a fact; don't nag.
- Last line, always: **"Cart is ready on safeway.com. Review it and check out yourself; I didn't place the order."**

## 7. Remember

- Add or update **Safeway picks** in `Grocery Products.md` for every item the user chose or confirmed: product as named on the site, size, buy conversion, the last price seen, and today's date.
- Update the price and date for saved picks that were used.
- Edit rows in place; keep the user's hand edits and notes.
- New staples the user mentioned ("I always have olive oil") go under **Staples**.
- Don't edit `Shopping List.md`. Ticking items off is the user's job, or the cookbook plugin's.
