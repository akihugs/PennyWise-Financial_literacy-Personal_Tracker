# Pennywise: Learn money. Master money.

A gamified financial literacy and personal finance prototype built with plain HTML, CSS and JavaScript. No frameworks, no build step, no backend.

## How to open it
Open `index.html` in a modern browser (double-click it). Nothing needs to be installed.

## Contents
- **Personal Finance Tracker:** balance, monthly income and expenses, category budgets, an interactive expense donut chart, savings goals, and a Transactions overlay (add, edit, delete).
- **Sims:** Mutual Fund Simulation (accelerated 30-day SIP) and Trading Simulation (five fictional stocks with Fundamentals, Financial Performance, and a SIP / Sell / Buy bar), plus Portfolio and Activity buttons. All money is virtual.
- **Learning:** two units (5 and 9 lessons), a vertical curved pathway, +20 XP per completed lesson, +50 XP for each consecutive-day streak day, golden mastery nodes.
- **AI Agent:** a Coming Soon page only. There is no chatbot.

## Folder structure
```
PENNYWISE/
  index.html        page shell: navigation container, content container, script tags
  css/style.css     the whole design system and responsive rules
  js/script.js      shared helpers, storage, main navigation, rendering, AI Coming Soon page
  js/tracker.js     tracker calculations, budgets, goals, donut chart, transactions overlay
  js/sims.js        trading, stock detail, tooltips, Portfolio, Activity, mutual fund and SIP simulation
  js/learning.js    lessons, quiz feedback, XP, streaks, mastery, learning pathway
  assets/           logo, mascot, icons, illustrations (empty: no assets were supplied)
```

## How the files connect
`index.html` links the stylesheet and loads the four scripts with `defer`, in this order: `script.js`, `tracker.js`, `sims.js`, `learning.js`. They are classic scripts that share one global scope. `script.js` loads first because it defines the shared helpers and state; once the page has loaded it draws the interface (`render()`). Each module registers its own click handlers.

## Money rules
- Total balance = opening balance + all income - all expenses.
- Monthly income and expenses count only the selected month.
- Savings goals are not expenses. They lower "Available to spend" but not the total balance.
- Editing or deleting a transaction simply changes the stored list, and every figure is recalculated from it, so nothing is counted twice.

## localStorage
Three separate keys in the browser's storage: `pennywise.v1` (tracker, learning, XP, streak), `pennywise.v1.sims` (virtual trading and the SIP experiment). Unreadable data is never replaced silently: a backup copy is saved under `pennywise.v1.corrupt` and the app starts empty with a notice. "Reset demo data" in the navigation (desktop) restores the sample data after confirmation.

## Known limitations
- No custom icons or Mr. LLAMA artwork were supplied: icons are inline SVG and the mascot is a simple drawn placeholder with one expression.
- Lessons have one question each. Sorting, budget-builder and dialogue activities are not built.
- Mutual funds are listed with a starting NAV and risk level but no separate category field.
- The demo budget has no "Savings" row, and the reset button is hidden on small screens.
- Stock prices, funds and company figures are fictional and deterministic. Nothing predicts real markets.
- Tested with scripted checks of the code (balance, trading, SIP, learning, storage), not in a real browser. Please check layout and touch behaviour yourself.
