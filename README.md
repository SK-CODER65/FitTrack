# FitTrack — all-in-one personal fitness app

Frontend-only React + Vite, with no backend, accounts, paid APIs or database. The dark green UI is responsive. All user data is stored in localStorage on the browser and origin.

## Run locally

1. Install Node.js (18+; Node 20+ recommended).
2. Extract the ZIP, open `fittrack` in VS Code, and open a terminal in that directory.
3. Run `npm install`, then `npm run dev`.
4. Open the local address printed in the terminal (usually http://localhost:5173).
5. To build a static production site: `npm run build`; Vite writes `dist/`.

## Features
- Overview: daily calories, protein, weekly plan, logged workout days, water tracking, meal totals.
- Workouts: editable weekly routines, custom exercises, sets/reps, actual weight/reps logging, completed sets, rest timer, saved history. Save before navigating away; an active session is not persisted until finished.
- Nutrition: per-100g starter food library (including Indian foods and vegetarian options), custom foods, portion scaling, edit/delete meals, copy previous day. Existing entries retain their original food values.
- Calculator: Mifflin–St Jeor BMR, activity factor, estimated calorie goal and macros; apply results globally.
- Progress: weight logs, recent calorie chart, heaviest logged sets and workout count.
- Settings: profile, custom targets, export/import JSON, reset.

## Notes
Starter nutrition data is illustrative, not a verified nutrition database. Use food labels or recipe calculations for accuracy. Default profile/targets and workout plan are editable examples, not individualized prescriptions. No wearable integration, exercise imagery, cloud sync or account system. Browser data can be erased by clearing storage; export backups. Keep the same browser and URL/port when using the app. `crypto.randomUUID()` requires localhost or HTTPS. The app needs internet to install dependencies initially; runtime does not fetch external data.

## Structure
`src/pages` contains the six screens; `src/components` contains reusable UI; `src/data` contains example foods and exercises; `src/utils` contains calculations and date utilities. `App.jsx` manages state, storage and hash-based navigation. `styles.css` controls appearance and responsiveness.
