# Firebase backend setup — MYSTRO TRADING

Supabase is not used. Firebase is the planned backend, but it is **not connected yet**.

## What is committed
- `firestore.rules`: deny-all baseline. This deliberately prevents browser clients from changing balances or financial records.
- `firebase-config.example.js`: template only; it contains no real project credentials.

## Required owner steps
1. Open https://console.firebase.google.com/
2. Create a Firebase project named `mystro-trading`.
3. Add a Web app named `MYSTRO TRADING Web`.
4. Copy the web app config values into a local copy named `firebase-config.js`. Do not share private service-account keys.
5. In Build > Authentication, enable Email/Password.
6. In Build > Firestore Database, create the database, then publish the repository's `firestore.rules` as the initial rules.

## Important
The initial Firestore rules deny all access by design. Do not loosen them to allow users to write their own balances, outcomes, payment approvals, or admin roles. Those operations require trusted server-side code (for example Cloud Functions) and role checks.

Manual MonCash/NatCash payments must remain pending until an administrator verifies the transaction. Never accept a screenshot alone as proof of payment. Do not use this prototype for real-money trading or deposits until applicable legal requirements, transparent odds/returns, server-side controls, and independent testing are complete.
