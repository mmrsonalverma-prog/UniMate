# UniMate — Campus Events, Splits, Study & Helpboard

**Live App:** [https://winged-standard-479913-p9.web.app](https://winged-standard-479913-p9.web.app)

UniMate is an all-in-one student campus hub and community application built with **Google Stitch**, **Google AI Studio**, and **Firebase**. It helps students discover campus events, split shared group expenses, manage study topics and doubts, and post or resolve peer requests on the Community Helpboard.

## Key Features
- **Campus Events & Clubs:** Browse upcoming events across categories (`Tech`, `Cultural`, `Workshops`), view schedules, and manage RSVPs.
- **Community Helpboard:** Create and browse `Offer`, `Need`, and `Help` listings, search or filter posts, and mark fulfilled requests as `Resolved`.
- **Splits:** Track shared student group expenses and settle up balances.
- **Study Hub:** Track revision topics, manage pending/solved doubts, and log focus timer sessions.
- **Security & Access Control:** User-scoped Firestore security rules and Firebase Hosting configuration.

## Repository Contents
- `web/` — Web frontend source code
- `public/` — Public static assets
- `design/` — UI design exports from Google Stitch
- `app/` — Mobile/Android module (optional)
- `firestore.rules` & `firestore.test.js` — Firestore security rules and unit tests
- `firebase.json` — Firebase Hosting and Firestore configuration

## Local Setup
1. Copy `.env.example` to `.env` locally and add your own keys (`.env` is gitignored and never uploaded to GitHub).
2. Install dependencies and run locally.
