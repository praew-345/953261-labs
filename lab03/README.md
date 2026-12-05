# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Pichayatida Pianchana |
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

`fetch` needs `await` twice: the first waits for the server's response, and the second (`res.json()`) waits for the body to be read and parsed. While waiting, my page shows "Loading menu…"; if the request fails, it shows a red error message with the HTTP status.


## AI-use statement

Yes, I used Claude to explain the lab sheet and help draft code. I tested everything myselfใ
