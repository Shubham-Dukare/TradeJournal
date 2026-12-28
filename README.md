# Trading Manager

Trading Manager is a browser-based trading journal that stores trades and screenshots in Google Drive.

## Features

- Record, edit, and delete trades
- Record a trader name or initials for each trade
- Calculate profit/loss and profit/loss percentage
- Track win rate, average wins/losses, streaks, and net profit/loss
- Filter trades by date, stock, strategy, trader, side, and result
- Upload and browse screenshots
- Automatically sync trades from Google Drive
- Preserve the Google sign-in session in the browser

## Google Drive setup

The app uses Google Drive API OAuth 2.0 and requires a Google Cloud project.

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a project.
3. Enable the **Google Drive API**.
4. Configure the OAuth consent screen.
5. Create an OAuth **Web application** client ID.
6. Add the URL serving `index.html` to the authorized JavaScript origins.
7. Replace the `CLIENT_ID` value near the top of the JavaScript in `index.html` with the new client ID.

Example:

```javascript
const CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
```

## Run locally

Serve the repository over HTTP because the Google APIs and OAuth flow require browser origins:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Add `http://localhost:8000` as an authorized JavaScript origin in the OAuth client configuration.

## Google Drive storage

After authentication, the app creates or locates a `TradingManager` folder in Google Drive:

- `MyTradingJournal.csv` contains the trade records.
- `screenshots/` contains uploaded trade screenshots.

The app requests the `drive.file` scope, which grants access to files that it creates or that the user selects through the Drive integration.

## CSV format

The journal CSV contains one row per trade and fields for serial number, date/time, stock details, trade side, quantity, prices, strategy, notes, P/L values, result, screenshot IDs, and creation time.

## Notes

- Use HTTPS or localhost for OAuth client origins.
- Sign out from the app to remove the saved browser session token.
- Clearing browser storage will remove the locally persisted session.
