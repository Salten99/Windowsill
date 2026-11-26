# Windowsill

House notes for the household: plants and watering, the floor plan and 3D view, chores, shopping and the move-in checklist.

## One-time setup

### 1. Shared database (Firebase, free)
1. Go to https://console.firebase.google.com and click **Create a project**. Google Analytics isn't needed.
2. **Build → Authentication → Get started**, then turn on the **Google** sign-in provider.
3. **Build → Firestore Database → Create database** (production mode, any nearby location).
4. In Firestore, open the **Rules** tab, paste in `firestore.rules`, replace the two example emails with your Google accounts, and click **Publish**.
5. **Project settings → Your apps → Web (</>)** to register a web app. Copy the `firebaseConfig` values into `firebase-config.js`.
6. **Authentication → Settings → Authorized domains** → add `YOUR-GITHUB-NAME.github.io`.

### 2. GitHub Pages
Push this folder to a GitHub repository, then **Settings → Pages → Deploy from a branch → main / (root)**.
The app is then at `https://YOUR-GITHUB-NAME.github.io/REPO-NAME/`. On iPhone, open it in Safari and use **Share → Add to Home Screen**.

### 3. Bring over your current data
In the claude.ai version, open **Household → Back up everything**. In the GitHub version, sign in, then **Household → Restore from a backup** and pick that file.

## Releasing an update
1. Change the page.
2. Bump `APP_VERSION` near the bottom of `index.html` **and** `version` in `version.json` to the same new value (for example `2026.12.01.1`).
3. Commit and push.

Copies of the app that are already open check `version.json` when they open or come back to the screen. If GitHub has a newer version, they show **Update now**, which reloads the new page.
