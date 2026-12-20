# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Pitchayatida Pianchana |
| **Nickname** | Praew |
| **Student ID** | 692115032 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| `GET /api/hello` | 200, `{ message: "Sawasdee from Kad Café" }` |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only menu items in that category |
| `GET /api/menu/:id` | 200, one menu item (404 `{ error: "..." }` if not found) |
| `POST /api/orders` | 201, the created order (400 `{ error: "..." }` if invalid `itemId` or `qty`) |
| `GET /api/orders` | 200, all orders (empty array `[]` at the start) |
| `DELETE /api/orders/:id` | 204, no body (404 `{ error: "..." }` if not found) |
| `Any other /api/*` | 404, `{ error: "No route ..." }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

`400 Bad Request` means the client sent invalid data while `404 Not Found` means the route or resource does not exist.

## AI-use statement

I used Gemini to debug the warm-up bugs, review `app.js` (Tasks 1–8). I tested and verified the code myself using `npm test`.