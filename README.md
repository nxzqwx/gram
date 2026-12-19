# Gram

A minimalist, offline-first protein and calorie tracker inspired by [Dime](https://apps.apple.com/app/dime-budgets-and-expenses/id1635280255), built as a single-file web app for iOS.

## Features

- **Quick Text Input:** Log food naturally in one line (e.g., `piletina 100g`, `2 jaja`, `riza 150`, `whey 1`). Supports both grams and pieces, ignores diacritics (`čćžšđ`), and shows a live preview before submitting.
- **Raw / Cooked Toggle:** Defaults to raw weight. Switch to cooked before logging (great for restaurants), or tap the `sirovo` / `kuhano` tag on any existing entry to recalculate immediately.
- **Clean Format:** Displays entries with timestamps, like `piletina 100g (23g P · 110 kcal)`.
- **24-Hour Cycle & Auto-Reset:** Live countdown to the daily reset. Reset time defaults to `00:00` and can be adjusted between `00:00` and `06:00` in settings.
- **7-Day History & Summary:** Quick strip to browse and log into the past 7 days, plus a `7d` overview with daily averages and progress bars.
- **Custom Foods & Manual Entry:** Includes a built-in food database, lets you save new items per 100g, and offers a `+ Ručno` button for quick manual entries.
- **Offline & Zero Dependencies:** Everything lives in a single `index.html` file with native Apple system fonts and no external scripts.
- **Customization & Backup:** OLED dark/light theme, editable daily targets, swipe-to-delete with undo, and JSON export/import.

## Privacy

All data is stored locally on your device using `localStorage`. Nothing is sent to a server, and there is no analytics or tracking.

## How to Use on iPhone

1. Open the live app in **Safari** (e.g., `https://YOUR_USERNAME.github.io/gram/`).
2. Tap the **Share** button (square with an upward arrow).
3. Select **Add to Home Screen**.

## Hosting

Since it is a single `index.html` file, you can host it anywhere for free — including **GitHub Pages** (`Settings → Pages → Branch: main → Save`).
