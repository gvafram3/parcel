# Handoff: parcel assignment work (14 Dec 2026)

Where things stand, so the work can continue from another session. Branch: **`fix/rider-assignment`** on `gvafram3/parcel`. Pull requests go to **`ApexA40/parcel` `main`** (the live site, `mnm-parcels.vercel.app`, deploys from there).

---

## Done and live

PR #46 (merged): **pickup charge and admin dashboard**
- Branch Settings → Charges: "Minimum charge per pickup". The manager sets any amount; the fixed GHC 10 floor is gone. Pickup Request starts from the station's minimum and refuses less.
- The admin dashboard no longer goes blank when the HR overview (`GET /api-admin/people/overview`) comes back without `attendance30`. The People & training section has its own error boundary.

## Pushed, waiting to be merged

PR from `fix/rider-assignment` → `ApexA40/parcel` `main`:
https://github.com/ApexA40/parcel/compare/main...gvafram3:parcel:fix/rider-assignment?expand=1

1. **Rider pop-up** (`src/screens/ParcelSelection/ParcelSelection.tsx`)
   - A failed rider request shows "Couldn't load the riders" with Try again, instead of "No riders available".
   - A problem with the fleet readiness check can't hide the rider list.
   - When the fleet rule (BLOCK) greys riders out, a note explains why (Fleet → Today, Fleet → Rules).
   - Fleet rule "Warn only": the manager types a reason, sent as `overrideReason`.
   - Parcel tick boxes have labels ("Select parcel …").
2. **Login** (`src/services/authService.ts`): no longer prints the token to the browser console.
3. **Route plan** (`src/components/RoutePlanPanel.tsx`)
   - The map opens at the current location of the person assigning ("You are here" dot); falls back to the station.
   - No parcel with a pin: a plain "No route to plan" message and the parcel list, not an error-looking warning.
4. **Assigning never waits on the route** (latest commit)
   - The Assign button is only disabled while an assignment is under way, never because the route isn't ready.
   - Planning gives up on Google after a few seconds and uses the built-in estimate; a planning crash just leaves no route.
   - If the server rejects the request with the route plan (400), the app retries once without it.
   - Refusals (4xx), like "rider has left", no longer end with "Please try again."

Checks on the branch: 331 unit tests and 24 browser tests pass; the production build works; the TypeScript errors are the same 137 as on `main` (none added).

## Open: needs the backend developer

### A. Assigning is refused: "*(rider)* has left *(company)* and can't be given work"
- From the HR availability gate on `POST /api-frontdesk/assign-parcels` (HR handout, section 2). It refuses riders whose HR record is `SEPARATED`, `ARCHIVED` or `EXIT_CLEARANCE`.
- Likely cause: HR is new on production and most riders have **no HR record**; the gate seems to treat "no record" as "left".
- Asked: check the rider's HR record (Stephen); don't block riders without an HR record; leave refused riders out of `GET /api-frontdesk/riders/office`; keep refusing with 409 and a message.
- Sent as `docs/BACKEND_ASSIGNMENT_REFUSED.pdf` (local only: `docs/` is git-ignored).

### B. Earlier note (rider list and HR overview)
- `GET /api-frontdesk/riders/office` returned an empty list (its `availability` parameter defaults to `true`). **Fixed by the backend** on 14 Dec; riders now appear.
- Still to confirm: that response shouldn't include `password` or security fields; the fleet rule set on production; `overrideReason` accepted.
- `GET /api-admin/people/overview` should return `attendance30` and the other keys in `docs/PEOPLE_BACKEND_SPEC.md` Part K.
- Sent as `docs/BACKEND_RIDER_ASSIGNMENT_AND_HR_OVERVIEW.pdf` (local only).

## Next

1. Merge the PR above and check on the live site: assign the two parcels without pins (Kiki, Millicent) to a rider; allow location and check the map opens where you are.
2. When the backend fixes item A, assign again. If it's still refused, get the exact message and the rider's HR status.
3. Then focus on **route planning** itself: parcels without pins can't be routed. Options to discuss: ask for a pin at registration, geocode the address text, or let the manager drop a pin from the route step.

## Notes for whoever continues

- **TypeScript isn't installed** in the project. `npx tsc` downloads a placeholder that checks nothing. Use `npx -p typescript@5.6 tsc -p tsconfig.app.json --noEmit` and compare with `main` (137 errors already there).
- Tests: `npm test` (unit), `npx playwright test` (browser, sample data only; never touches the real backend).
- `docs/` is in `.gitignore` on `main`, so handover notes and PDFs there don't get pushed. Send PDFs directly.
- Rider Android app: build it from GitHub Actions ("Android rider app" workflow → Run workflow → production or test). Local builds need JDK 21 and `./gradlew assembleDebug` in `android/` (the npm `android:apk` scripts fail on Windows at the `./gradlew` step).
- Keep notes for the backend developer short: per issue, the endpoint, what happens, likely cause, and a short "Please" list.
