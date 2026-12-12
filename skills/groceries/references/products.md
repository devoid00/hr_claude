# products: saved picks and staples

## Memory note format

`~/Documents/notes/lists/Grocery Products.md`. If it's missing, create it with
exactly this skeleton:

```markdown
---
type: grocery-products
store: Safeway
updated: <today>
---
How `/hr:groceries` shops for me. Edit freely; it's read fresh every run.

## Staples (skip unless asked)
- salt
- kosher salt
- black pepper
- ground black pepper
- olive oil
- extra-virgin olive oil
- neutral oil
- oil spray
- red pepper flakes
- crushed red pepper
- garlic powder

## Safeway picks
| Ingredient | Product (as named on safeway.com) | Size | Buy unit / conversion | Last price | Updated |
|---|---|---|---|---|---|
```

The "Buy unit / conversion" column says how recipe amounts map to this product:
- `1 head ≈ 10 cloves`
- `1 clamshell ≈ 2 cups leaves`
- `each`
- `per lb`

## Matching an item to a row

1. Start from the item's `text`. Lowercase it, then remove:
   - parentheticals: `(optional)`, `(about 1 pound)`, `(half a 16-oz jar)`
   - leading quantities and units in custom items ("8 oz mushrooms" → "mushrooms")
   - size words when a pick exists without them ("large yellow onion" → "yellow onion" if only that row exists)
2. `X (or Y)` / `X or Y`: use **X**, unless a row exists for Y and none for X.
3. Ignore `prep` (chop, juice, mince).
4. Match a row whose Ingredient equals the normalized name, or is its singular or plural. If several rows match, take the most specific: "fresh basil leaves" beats "basil".
5. A staple matches the same way. A staple only skips the item when the whole normalized name is a staple: "garlic powder" is a staple, but "garlic" is not.

## Mode: products

When the user wants to review or change picks:
1. Read the note and show the picks table plus the staples.
2. Make the requested change with Edit on that row or bullet. Never rewrite the file wholesale. Bump `updated:` in the frontmatter.
3. For "my usual garlic is X", add or update the row. A price is optional; leave it blank until the next cart run sees one.
