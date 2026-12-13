# RE Garage

An offline-first, local-only Progressive Web App for motorcycle maintenance records.

## Included
- Motorcycle profiles (preloaded with Thunderbird 350, Classic 350 (2014), Himalayan 411)
- Service history
- Fuel entries
- Expenses
- Local JSON backup and restore
- Installable PWA shell and service worker

## Run locally
A PWA service worker requires HTTPS or localhost. For a quick local test:
1. Install Python 3 if needed.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`
4. Open `http://localhost:8000` in your browser.

For use on your Android phone, deploy this folder to any static host that provides HTTPS, or use a local development server on your network. The app itself has no server-side database and stores records in browser local storage.

## Important
- Export JSON backups regularly.
- Clearing site data can erase records.
- Local-only storage does not sync between devices.
- Starter odometer values are placeholders except the Himalayan's approximate 20,000+ km. Confirm and update them before relying on service intervals.
