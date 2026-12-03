# Ledger — materials and expense sheets

A static browser application for tracking material prices, cash and other fund issuances, itemized expenses, receipt submission, and submitted funding periods. Data and receipt photos are stored in IndexedDB on the current browser and device; there is no cloud database, automatic OCR, or user sign-in in this app. Export backups regularly from Funds & history.

## Audit workflow

Record each fund issuance and its payment method, issuer, date, and amount. Record each expense with its payment method and receipt status. Cash on hand equals cash issuances less expenses marked cash; previous records are marked Unspecified because the earlier app did not record payment method. Use the status button to mark receipts submitted, pending, or unavailable. These flags are user declarations, not independent verification.

When reviewing a period, check recorded expenses against amounts for receipts marked submitted; the difference remains visible, including expenses without receipts. Enter actual remaining cash and other funds. The app shows expected minus actual differences. Submission archives a read-only copy and starts a fresh period; it does not automatically carry funds forward. Material price records remain searchable. Export the CSV expense sheet for review; receipt photos are available in the app and JSON backup, not included in the CSV.

## Run locally

Run `python3 -m http.server 8000 --directory dist` and open `http://localhost:8000`.

## GitHub and Vercel

Upload the source files to a GitHub repository. In Vercel, import the repository, choose the Other framework preset, set the output directory to `dist`, and use no build command. The downloadable GitHub/Vercel package includes a `vercel.json` configuration.

Browser data is scoped to the website address. Before switching addresses or devices, export a JSON backup from the current address and import it at the new address. Import replaces current records. GitHub and Vercel host the code, not the app's browser-local records. This application does not protect access with its own sign-in; deployment access depends on the hosting configuration.
