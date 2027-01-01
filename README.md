# Little by Little · 2027

A local-first, installable personal dashboard starter.

## What it does
- Password-derived AES-GCM encryption for the app data stored in IndexedDB.
- Habit schedules and daily check-offs.
- Calendar events, savings goals, monthly category budgets, expense entry and spending-by-category chart.
- Bible reading, broadcast toggle, hours log and Japanese practice counter.
- Multiple trip countdowns with editable itinerary and packing items, shopping list, chores, household projects, go-bag list and memories.
- Manual period-start logging.
- PWA manifest and offline service worker.

## Important privacy and backup notes
Your personal entries are encrypted in this browser's IndexedDB. The app does not send entries to a server. The app files themselves must be served from HTTPS to install as a PWA and to use Web Crypto. Your passphrase cannot be reset. Export encrypted backups regularly and keep your passphrase separately. iOS can remove website data; do not treat the phone as your only backup.

## Free hosting / iPhone installation
The source is free. To install as a home-screen web app, publish this folder as a static HTTPS site. GitHub Pages is one free option (subject to GitHub's current terms and availability):
1. Create a GitHub repository and upload the contents of this folder.
2. In repository Settings → Pages, deploy from the main branch and root folder.
3. Open the resulting HTTPS URL in Safari on your iPhone.
4. Tap Share → Add to Home Screen.

No paid database, account service, or subscription is used. This project does not include an Apple login.

## Current limitations
This is a first working build, not a professionally audited security product. It uses browser-local storage, not iCloud sync. Some add/edit flows use native prompts for simplicity. The spending chart becomes useful once transaction-entry functionality is added in a future iteration. Test backups before relying on the app for irreplaceable records.
