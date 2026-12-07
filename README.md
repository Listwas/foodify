# Foodify

Foodify is a dinner planner for one household. Plan meals for the week, discover recipes, and check off ingredients as you shop.

**[Open the live demo](https://foodify-crc.pages.dev/)**

<p align="center">
  <img src="docs/images/weekly-plan.png" width="230" alt="Weekly dinner plan with scheduled meals">
  <img src="docs/images/discover.png" width="230" alt="Recipe discovery card with nutrition and swipe controls">
  <img src="docs/images/recipes.png" width="230" alt="Recipe library with search and filters">
</p>

## Features

- Plan meals in a weekly agenda or a monthly calendar, then swap or mark them as cooked.
- Browse, filter, edit, and save recipes from the built-in library or add your own.
- Swipe through recipe suggestions. The browser-based recommendation engine ranks recipes using ingredient preferences, swipes, and cooking history.
- Build a shopping list and tick off ingredients. Plans and preferences stay in your browser and can be exported as a backup.

## Tech stack

React, TypeScript, Vite, IndexedDB, and a service worker for offline use. Optional recipe generation uses a Cloudflare Pages Function and Gemini.

## Run locally

With Node.js 22.12 or newer, run from the repository root.

```sh
cd frontend
npm ci
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/). The local Vite server runs the planner and recommendation engine without a key. See the [development guide](docs/DEVELOPMENT.md) for the optional Gemini function, deployment, and recipe data maintenance.

## Tests

From `frontend/`, run `npm test`. Use `npm run build` to create the production build.
