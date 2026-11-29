# 953261 Lab 2 — Kad Café (Modern JavaScript)

| | |
|---|---|
| **Name** | Pitchayatida Pianchana |
| **Nickname** | Praew |
| **Student ID** | 692115032 |
| **Section** | 701 |

## How to run

```bash
cd lab02
npm run warmup   # Part B
npm test         # Part C
npm start        # Part D — the daily report
```

## My own function (Part D)

`itemsWithTag(menu, tag)` returns an array of the names of all menu items
that have the given tag (e.g. "spicy"). It uses `filter` to keep the items
whose `tags` array includes the tag, then `map` to extract each item's name.

## What I learned today

I use `map` to transform every item, `filter` to keep only items that match a condition, `find` to get one item and `reduce` to combine many values into one.

## AI-use statement

I used Claude in this lab for the following:
- Reviewing my code and explaining why some tests failed (e.g. Task 7 failed because I used the wrong property name, `menuId`).
- Explaining what Part D asks for and suggesting a structure for `app.js`.
