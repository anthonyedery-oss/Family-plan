# Family Training Calendar

A two-year family worship and discipleship plan. Families create an account, set up their names and
children's ages, and their plan is saved to that account so it opens on any phone or computer.

## What is in this folder

- `index.html`: the whole app.
- `manifest.webmanifest`, `icons/`, `sw.js`: let families add it to their Home Screen and open it offline.
- `firestore.rules`: the database rules. Each family can read and change only its own plan.

## Where data lives

Accounts use Firebase Authentication (email and password). Each family's plan is one record in Cloud
Firestore at `families/{account id}`. Pilot check-ins a family chooses to send are stored in `checkins`,
readable only in the Firebase console.

The Firebase settings inside `index.html` (API key and project ID) are not secrets. Google designs them
to be public; the database rules are what protect each family's plan.
