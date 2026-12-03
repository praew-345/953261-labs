# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Pitchayatida Pianchana |
| **Nickname** | Praew |
| **Student ID** | 692115032 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

fetch requires two await calls: the first waits for the server response, and the second (res.json()) parses the body into an object.

## AI-use statement

Yes, I used Claude to explain the lab sheet and to check why my code gave an error.
