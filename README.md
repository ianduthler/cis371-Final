# Assignment Tracker

A small Vue + Vuetify app backed by Firebase Auth and Cloud Firestore. Each user sees their own assignments, plus a shared list of courses.

## Setup
1. In the Firebase console, create a project. Turn on **Authentication > Email/Password** and create a **Firestore** database.
2. Under **Project settings > Your apps**, add a web app and copy its config into `firebaseConfig` in `index.html`.
3. In **Firestore > Rules**, paste the contents of `firestore.rules` and publish.
4. Add shared courses by hand in Firestore: collection `courses`, documents with `name` and `instructor` fields.
5. Under **Authentication > Settings > Authorized domains**, add your GitHub Pages domain (for example `yourname.github.io`).

## Run locally
Open `index.html` in a browser or serve the folder with any static server.

## Deploy
Push this folder to a GitHub repo, then enable **Settings > Pages** on the `main` branch.

## Importing Blackboard data
After running `blackboard_scraper.py`, use the "Import from Blackboard" box to load `blackboard_data.json`. Assignments already in the list are skipped.
