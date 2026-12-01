# EUREGAA Purchase Tracker
Static PWA, no server database, login or external dependencies.

## Install on Android
Deploy all files in this folder to an HTTPS static host (e.g. GitHub Pages). Open the resulting URL in Chrome, wait for initial load, then use Install app or Chrome menu > Add to Home screen. Keep the same URL and browser profile. Offline mode requires a successful first online load. For local desktop testing run `python -m http.server 8000` and open http://localhost:8000.

## Use
After sending an invoice on WhatsApp, enter supplier, amount and sent time, optionally attach invoice, then save. Open Record payment when paid, enter actual timestamp from receipt, optionally receipt arrival timestamp and attach receipt, then Save changes. Timers use stored timestamps, so reopening the app resumes elapsed time. Reports group by invoice sent date; week starts Monday. Total delay sums completed requests (overlapping waits may double count). Export Excel creates an Excel-compatible XML workbook, not native XLSX. Backup JSON includes photos; restore replaces existing records. Store backups securely. Browser storage can be cleared or evicted; back up regularly. No automatic WhatsApp or bank integration. Files are limited to 15 MB each. No background alerts.
