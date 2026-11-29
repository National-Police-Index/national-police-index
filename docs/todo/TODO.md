# TODO

Open follow-ups. Add new items at the end of a section; delete an item (don't strike it through) once it's done and say where in the commit message.

## After the search rewrite (PR #47, deployed 2026-11-29)

- **Remove California's old `search_prefixes`.** Name search reads `name_prefixes` in every state now; nothing reads `search_prefixes`. Once the new search has been live for a few weeks without problems, delete the field from California records and the `(state, search_prefixes CONTAINS, last_name)` index, and drop its entry from `firestore-indexes-full-name-lower.json`. Deleting the field is a production write; the index can go first.
- **Fill in missing `searchQueries`.** Badge-number searches and agency-filtered name searches still read `searchQueries`. `florida-discipline` has none at all, and Mississippi (3), North Carolina (4) and West Virginia (1) have records without it. Run `npx tsx scripts/addSearchQueriesByState.ts <state>` for those states, then `npx tsx benchmark/verifyTokenCoverage.ts <state>`.
- **Decide on single-word search order.** Searching "smith" lists everyone with a name word starting "smith" in last-name order, so "Andrews-smith" comes before the plain Smiths. That's consistent with the sort, but showing exact surname matches first may be friendlier.
- **Look at the "No matches on this page yet" screen in a browser.** Shown when a sparse search stops short on a page (`app/states/[state]/StatePageClient.tsx`, `app/states/[state]/[id]/page.tsx`, `components/common/CursorPagination.tsx`). Typechecked and linted, never viewed.

## Infrastructure

- **Delete old Cloud Functions build images.** The 2026-11-29 deploy warned it couldn't clean them up, which can add a small monthly bill. Redeploy, or delete them at https://console.cloud.google.com/gcr/images/police-index/us/gcf.
- **Upgrade the Firebase CLI.** The local CLI was 13.29.1 when 15.x was current. It deployed fine, but its framework integration only knows Node 16/18/20 and warns about 22.
- **Plan the next Node.js upgrade.** The server function runs on Node 22 (`engines.node` in `package.json`). When Google announces its decommission date, raise the version before then, or deploys start failing as they did with Node 20 on 2026-10-31.
- **Resolve the eslint peer-dependency conflict.** `@eslint/js` 10 expects eslint 10 while the repo pins eslint 9, so `npm ci` needs `--legacy-peer-deps` (in CI and locally).

## Data pipeline

- **Key agency statistics by state as well as name.** `scripts/generateAgencyStats.ts` writes `statistics_per_agency/<agency-name>`, so same-named agencies in different states overwrite each other. Needs the app's agency pages to read the new key too.
- **Explain or remove the Kansas / Arizona exclusion** in `scripts/normalizeDatesByState.ts`, which refuses both states without saying why.
- **Georgia records with the first name in the surname field** ("Clure" / "Mc"). Search finds them, but slowly (about 1.5s). Fix the source data on the next Georgia upload.
- **Texas: why the first `addNamePrefixesByState.ts` run died.** It stopped partway with no error on 2026-11-15; a re-run completed cleanly. If it recurs on another large state, capture the full output.
