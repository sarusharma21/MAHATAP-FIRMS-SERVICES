# LEDGERLY V5 — Loan & Credit Ledger

A landscape-first, responsive personal loan record-keeping web app prototype.

## Included features
- Left-side searchable people directory.
- Separate ledger for every person and multiple independent loans per person.
- Loan date, principal, annual simple-interest rate, label and notes.
- Dated repayments linked to a specific loan.
- Reducing-balance simple interest: interest accrues daily on outstanding principal; each repayment is applied to accrued interest first, then principal.
- Current outstanding principal, accrued interest and total due.
- CSV export, PDF loan statement, JSON backup and restore.
- Local browser storage in demo mode.
- Optional Google sign-in and Firestore cloud sync, with per-user Firestore rules.
- Responsive layout and basic service worker shell caching.

## Important calculation convention
This prototype uses daily simple interest with a 365-day year. It does not compound interest. Repayments are allocated first to accrued interest and then to principal. This is one reasonable ledger convention, but the parties' written loan agreement and applicable law should determine the actual method. This app is a record-keeping tool, not a bank, lender, payment processor, or source of legal/accounting advice.

## Run locally
Because the app uses JavaScript modules, open it through a local web server rather than double-clicking `index.html`.

Python example:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Enable Google sign-in and cloud sync
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App in the Firebase project and copy its Firebase web configuration.
3. In the project folder, copy `js/firebase-config.example.js` to `js/firebase-config.js`.
4. Replace the placeholder values with the web app config from Firebase.
5. In Firebase Authentication, enable Google as a sign-in provider.
6. Add your development and production website domains to Authentication > Settings > Authorized domains.
7. Create a Firestore database.
8. Open Firestore Rules and publish the contents of `firestore.rules`.
9. Serve the site over HTTPS (or localhost for development), then sign in with Google.

The app stores each person's records under:
`users/{your-auth-uid}/people/{person-id}`

The Firestore rules restrict reads and writes to the authenticated user's own UID. Do not loosen these rules to public access.

## Deploy
You can host the static files on GitHub Pages or another static HTTPS host. For GitHub Pages, upload the project contents (not the ZIP itself) to a repository, then enable Pages in repository settings. Add the published domain to Firebase Authentication's authorized domains.

## Gmail vs Firebase
A Gmail address / Google account can be used to sign in. Gmail itself is not a suitable database. Firestore is the cloud database; Google sign-in authenticates the account. The app does not read your Gmail inbox.

## Data and safety notes
- Demo mode uses localStorage in the browser and is not automatically shared between devices.
- Cloud mode requires your own Firebase project configuration and Google sign-in.
- Export JSON backups periodically. Keep backups private because they contain personal financial records.
- This prototype does not connect to bank accounts, UPI, or payment rails.
- Before relying on it for important records, test calculations against manually checked examples and keep original receipts/agreements.
