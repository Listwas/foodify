# Developing Foodify

## Recommendation engine

The browser ranks recipes from the household's own signals. Inverse document frequency gives distinctive ingredients more weight than ingredients found across much of the library.

- Cooking is the strongest implicit signal, followed by likes and planned meals. Passes count against a recipe's ingredients. Explicit ingredient preferences carry more weight.
- Shrinkage keeps scores near zero until enough evidence accumulates. Recent feedback counts more than older feedback.
- Recent meals and repeated proteins rank lower. About a third of the discovery deck explores less familiar meals, and a fresh profile starts with a varied deck.
- Passed recipes become eligible again after 90 days. Hidden recipes stay hidden until restored. Recommendation explanations omit pantry staples.

The [TypeScript engine](../frontend/src/engine) was ported from the earlier Python implementation. The [parity test](../frontend/src/engine/parity.test.ts) compares its scores with a checked-in reference fixture.

## Deploy to Cloudflare Pages

From `frontend/`, install dependencies and log in to Wrangler before deploying. `npm run deploy` builds the static site and uploads the Pages Functions to the `foodify` project.

```sh
npm ci
npx wrangler login
npm run deploy
```

For a Git-connected Pages setup, use the repository root, `cd frontend && npm ci && npm run build` as the build command, and `frontend/dist` as the output directory. `frontend/public/_redirects` handles deep links. The service worker precaches the app and recipe library for offline use.

### Optional recipe generation

The planner and local suggestions run without a key. The optional **Generate** action calls a [Pages Function](../functions/api/generate.ts). From `frontend/`, set the secret on the Cloudflare project. The function's requests count toward the configured key's quota.

```sh
npx wrangler pages secret put GEMINI_API_KEY --project-name foodify
```

## Browser storage and backups

IndexedDB stores plans, swipes, and preferences separately in each browser. **Taste → Your data → Export** writes a JSON backup that can be imported in another browser. To convert a database from the previous server version, run from the repository root:

```sh
python tools/migrate_state.py path/to/foodify.db
```

Editing a recipe in place keeps its ID and history. Saving a copy creates a new ID and links it to the original. Generated recipes can use a credited stock photo of a similar dish. Users can replace it or upload their own.

## Maintain the recipe library

The checked-in [recipe library](../frontend/public/recipes.json) is seeded from TheMealDB. To update it, run from the repository root:

```sh
python -m venv .venv
.venv/bin/pip install -r tools/requirements.txt
.venv/bin/python tools/seed.py                  # import meals and estimate macros
.venv/bin/python tools/seed.py --skip-nutrition # import meals only
```

`seed.py` skips existing meals and estimates nutrition for recipes still missing estimates. The Gemini key for this script belongs in `tools/.env`. Rerun after quota resets to continue. Commit the updated `recipes.json` to publish the changes.
