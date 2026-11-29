# National Police Index

A web application for searching and exploring police officer employment records, certification status, and disciplinary actions across the United States.

## Features

- Search police officers by name, badge number, or agency
- View detailed officer profiles and employment history
- State-specific statistics and analytics
- Responsive design with modern UI/UX
- Real-time data updates

## Tech Stack

- **Framework**: Next.js 15 (App Router) with React 19
- **Database**: Firebase Firestore
- **Styling**: SCSS Modules + Tailwind CSS
- **Hosting**: Firebase Hosting, with server-side rendering in a Cloud Function (Node.js 22)
- **Analytics**: Google Analytics 4 (see `README-ANALYTICS.md`)

## Prerequisites

- Node.js 22 (the version the server function runs on; set in `package.json` `engines`)
- npm
- Firebase CLI (`npm install -g firebase-tools`), logged in with access to the `police-index` project
- For the data scripts and benchmarks: the Firebase service account key as `firebase-service-account.json` in the repo root (git-ignored), or its JSON in `FIREBASE_SERVICE_ACCOUNT`

## Installation

1. Clone the repository:
```bash
git clone https://github.com/National-Police-Index/national-police-index.git
cd national-police-index
```

2. Install dependencies:
```bash
npm install --legacy-peer-deps
```
(`--legacy-peer-deps` because `@eslint/js` 10 expects eslint 10 and the repo pins eslint 9.)

3. Create `.env.local` with the variables listed under [Environment Variables](#environment-variables).

## Available Scripts

- **Development server**:
```bash
npm run dev
```
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

- **Build**:
```bash
npm run build
```
Creates an optimized production build

- **Production server**:
```bash
npm start
```
Runs the app in production mode

- **Linting**:
```bash
npm run lint
```
Runs ESLint to check for code quality issues

## Project Structure

```
├── app/                # Next.js app directory
├── components/         # Reusable React components
├── hooks/             # Custom React hooks
├── lib/               # Utility functions and Firebase setup
├── public/            # Static assets
└── styles/            # SCSS styles
    ├── abstracts/     # Variables and mixins
    ├── base/          # Base styles
    ├── components/    # Component styles
    ├── layout/        # Layout styles
    └── pages/         # Page-specific styles
```

## Updating State Data

When you update the database with new data for a specific state, you need to run several scripts in sequence to ensure data integrity, search functionality, and statistics are properly updated. The checklist below covers every step for uploading a new state or re-uploading an existing one; the commands for each step follow it.

### Checklist

- [ ] **Before you start:** the state has `hasData: true` in `constants/states.ts` (step 3 rejects states without it, and the site only lists states that have it).
- [ ] **1. Normalize names:** fills in `full_name` where it's missing.
- [ ] **2. Build search words:** writes `searchQueries`, the whole words that badge-number searches and agency-filtered name searches match on.
- [ ] **3. Normalize dates:** adds `start_date_iso` / `end_date_iso` for the date filters.
- [ ] **4. Build name prefixes:** writes `name_prefixes`, which name search reads. Until this runs, the state's officers can't be found by name.
- [ ] **5. Refresh statistics:** the state's totals, then its agencies' totals.
- [ ] **6. Verify search tokens:** every record has `name_prefixes` and well-formed `searchQueries` (0 missing, 0 mismatched, 0 old-format).
- [ ] **7. Verify search:** real officers from the state are found the ways people type their names (must end `ALL PASS`).
- [ ] **8. Spot-check:** `statistics_per_state/<state>` shows today's `last_updated` and a sensible `Total Officers`, and a few officers come up in the UI.

### Commands

Set the state once, as the full, lower-cased name stored in each record's `state` field (e.g. `minnesota`, `new-mexico`). Every script processes only the state you pass it and writes to production Firestore through the Firebase Admin SDK, using the service account in `firebase-service-account.json`. Times are from Minnesota (49,168 records); California (about 505k records) takes roughly ten times longer.

```bash
STATE=minnesota

# 1. Normalize names (about 1 min; a no-op when the upload already has full_name)
npx tsx scripts/normalizeStateData.ts $STATE

# 2. Build search tokens (about 5 min)
npx tsx scripts/addSearchQueriesByState.ts $STATE

# 3. Normalize dates (about 4 min)
npx tsx scripts/normalizeDatesByState.ts $STATE

# 4. Build name prefixes (about 4 min; only writes name_prefixes)
npx tsx scripts/addNamePrefixesByState.ts $STATE

# 5. Refresh statistics (about 2 min, then about 6 min)
npm run generate-stats -- $STATE
npm run generate-stats-agencies -- $STATE   # ALWAYS pass the state: without it this runs every state (24+ hours)

# 6. Verify search tokens
npx tsx benchmark/verifyTokenCoverage.ts $STATE --strict

# 7. Verify search, on the fixed sample and on a fresh random one
npx tsx benchmark/verifySearchRecall.ts $STATE
npx tsx benchmark/verifySearchRecall.ts $STATE --seed=random
```

**Re-running is safe.** Every step can be re-run at any time and simply redoes its writes. There's nothing to delete first. Steps 1–3 keep a progress file in the repo root (git-ignored), but only so an interrupted run of step 1 can pick up where it stopped; it prints `Resuming an interrupted run…`, and `--fresh` forces a restart.

**Known limitations:**
- `scripts/normalizeDatesByState.ts` refuses `kansas` and `arizona`.
- Agency statistics are stored under a document ID built from the agency name alone, so same-named agencies in different states share one `statistics_per_agency` record: each state's run counts its own officers, but the last run overwrites the other's. See `docs/todo/TODO.md`.

### Search test suites

The search tests are state-agnostic: every state, California included, runs the same suites. Every pull request runs them in CI (`.github/workflows/search-tests.yml`, about 10 min): the token contract below, then search recall across every state on a fresh random sample. The job summary shows the seed for replaying a failure. CI only covers code changes; data uploads have no PR, so steps 6–7 above are still how an upload is verified. Besides steps 6–7:

- `npx tsx benchmark/verifySearchTokens.ts`: offline (no Firestore). Checks that the tokens the pipeline stores agree with the search filter, on real record shapes from production. Run it after changing the tokenizer in `lib/officerSearch.ts`.
- `npx tsx benchmark/verifySearchRecall.ts` with no state runs across every state with data, plus the named regression queries. Results are saved to `benchmark/results/` (git-ignored); compare two runs with `--compare=<earlier.json>`. A failing `--seed=random` run prints its seed; replay it with `--seed=<n>`.

## Firebase Deployment

Nothing deploys automatically: merging to `main` only runs the search tests. Deploy by hand from an up-to-date `main`:

```bash
git checkout main && git pull
firebase deploy --only hosting --project=police-index
```

This builds the Next.js app and deploys both the static files (Firebase Hosting) and the server-side rendering function `ssrpoliceindex` (Cloud Functions, `us-central1`). It takes about 10 minutes. The function's Node.js version comes from `engines.node` in `package.json`; when Google retires that version, deploys fail until it's raised.

Firestore indexes are not deployed from this repo; they live in the Firebase console. Add a new composite index with `gcloud firestore indexes composite create` rather than `firebase deploy --only firestore:indexes`, which can delete indexes missing from a local file.

## Environment Variables

Create a `.env.local` file with the following variables:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
NEXT_PUBLIC_GA_TRACKING_ID=G-XXXXXXXXXX
```

CI (`.github/workflows/search-tests.yml`) reads the six `NEXT_PUBLIC_FIREBASE_*` values from repository secrets.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
