# Jordan Trip Planner v5 — Firebase collaboration build

## Included files
- `index.html`: existing v4.3 planner UI with Google sign-in, role-aware UI, cloud state sync and hotel voting.
- `firebase-config.js`: public Firebase Web App config for `jordan-98dfe`.
- `firestore.rules`: paste into Firebase Console → Firestore Database → Rules, then Publish.
- `manifest.webmanifest`
- `service-worker.js`
- `README.md`

## Existing Firebase project
This build reuses the existing Firebase project `jordan-98dfe` and its registered Web App. It does not create a new Firebase project or require Firebase Hosting.

## Before deploying
1. From the currently published v4.3 site, use “下載資料備份” and keep the JSON file safe. The old site is session-only; its in-memory edits will not automatically migrate.
2. In Firebase Console → Firestore Database → Rules, replace the old email allow-list rules with the contents of `firestore.rules`, then Publish.
3. Confirm Authentication → Sign-in method → Google is enabled.
4. Confirm Authentication → Settings → Authorized domains includes `a0815806.github.io`.
5. Keep the Firebase project on Spark. Do not upgrade to Blaze for this build.

## GitHub Pages deployment
Upload all five runtime/site files (`index.html`, `firebase-config.js`, `manifest.webmanifest`, `service-worker.js`, `README.md`) to the repository root on `main`. `firestore.rules` is a separate Firebase Console file; it does not need to be uploaded to GitHub for the app to run, but keep it with your project backup.

## Roles and behavior
- Owner account is identified by the verified email `a0815806@gmail.com`.
- Any Google account can sign in, but non-owner users need an unused invitation URL.
- Invitations can be shared as a URL or entered manually as a code. They expire after 7 days and are single-use. They are redeemed in a Firestore transaction; the raw token is not stored in Firestore (only its SHA-256 hash is used as the document ID).
- Invited members are `viewer`: they can read the trip and submit/update only their own hotel vote; they cannot edit trip state.
- Owner can edit trip state, create invites, and confirm a hotel.
- Hotel votes are stored separately in `hotelVotes` documents.

## Important limitations
- The trip planner state is stored in one Firestore document (`trips/jordan-2027`). Firestore documents have a 1 MiB maximum. The app warns before saving if the serialized state exceeds 850 KB. Use image URLs where possible; local images are compressed before being embedded.
- Firebase Storage uploads are not implemented. Attachments remain URL fields / JSON export only.
- Do not store passport numbers, door codes, payment card details, or other highly sensitive secrets.
- Firebase Spark has quotas and service limits. This app does not auto-upgrade the project; if quota is exceeded, writes/reads may be throttled or denied until quota resets.
- This package has not been authenticated against your live Firebase project from this environment. The local code and rules require a live-console setup and real account testing before treating production access as verified.

## Suggested acceptance tests
1. Owner Google login creates the trip document and owner membership if this is the first run.
2. Owner creates an invite; raw invite URL is copied and expires in 7 days.
3. A second Google account redeems the invite once and receives viewer membership.
4. The second account can read the trip and vote for a hotel.
5. The second account cannot modify the trip document, member roles, invites, or another member's vote.
6. A second redemption attempt fails.
7. A signed-in user without an invite cannot read trip data.
8. Both devices show the same state and hotel votes after snapshots update.


## Map-link compatibility fix
Daily place-map, daily Google route, and place-library map links use standard anchor navigation rather than JavaScript popup windows. The two-point distance route navigates in the current tab to avoid popup blockers.


## Daily Google Maps driving route (v6)
The daily route link reads the selected day's `stops` array in its saved order, resolves each stop against the place library, prefers exact latitude/longitude when available, and builds a Google Maps Directions URL with the first stop as origin, the last stop as destination, and all intermediate stops as ordered waypoints. The route link opens in the current tab to avoid popup/new-tab blockers. Google Maps itself may impose waypoint limits depending on device/browser; keep a day to a practical number of stops.
