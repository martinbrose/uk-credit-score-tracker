# UK Credit Score Tracker

Check your Experian, TransUnion and Equifax credit scores once a week and keep a private history of them. No logins, no passwords: you read each score on the provider's own website or app and type it in. The numbers stay on your device.

![Dashboard with three score dials and the score history (sample data)](docs/dashboard.png)

*All screenshots use invented sample data.*

## Use it

- **In your browser:** https://martinbrose.github.io/uk-credit-score-tracker/
- **As a desktop app (Mac or Windows):** open the [Claude version](https://claude.ai/artifact/8ytsWEy8DEuB1YijLSFyqL) in the Claude desktop app and choose **Install as app**. That adds a due-date notification, a menu bar (or tray) item and a Dock badge. It needs a Claude account and the Claude desktop app.

Each copy keeps its own data. To move your history between them, export it from one and import it into the other.

## What it does

- **Weekly check.** Walks you through the three UK credit reference agencies in turn:
  - Experian, on Experian's own site or app
  - TransUnion, through Credit Karma
  - Equifax, through ClearScore
- **Bands and history.** Shows each score's band and how it has moved, on a separate chart per agency with that agency's published bands shaded behind the line. Each chart carries its change over the past week and over four weeks. Each agency uses its own scale, so the scores can't be compared with one another.
- **An example to start from.** Before your first reading, the dashboard shows a clearly marked example — invented numbers, never saved — so you can see what the dials and charts will look like. It goes for good as soon as you save a real reading.
- **Extra details and notes.** Optionally records the date the provider last updated the score, alerts, credit utilisation, new hard searches and notes. You can also add timeline notes, such as "moved house", which appear behind the charts.
- **Tips.** Gives a few fixed, plain-English tips, such as when utilisation is over 30% or a score drops by 20 points or more.
- **Reminders.** A weekly calendar reminder (.ics). In the desktop app, also a notification on the due date and a menu bar item.
- **Export, import and backup.** Exports to CSV or JSON, imports with every row checked, and offers a backup after each check. In Chrome and Edge it can rewrite a backup file you choose after every check.
- **Optional passphrase lock.** Encrypts your readings on your device.

![Weekly check, step 1: Experian](docs/weekly-check.png)

<details>
<summary>First run, before you have any readings</summary>

![The dashboard before the first check, showing a clearly marked example](docs/first-run.png)

</details>

<details>
<summary>Dark mode</summary>

![Dashboard in dark mode (sample data)](docs/dashboard-dark.png)

</details>

## Privacy

- **No logins and no passwords.** The app never signs in for you, never reads the providers' pages and never asks for passwords, codes or bank details. If you let an AI assistant use the [quick-entry screen](#use-it-with-an-ai-assistant), what it reads goes to that assistant's provider.
- **Nothing leaves your device.** Readings are stored in your browser's storage for this website, or in the desktop app, on your device. The page makes no network requests at all. This copy enforces that with a Content Security Policy that blocks every connection. It has no analytics, cookies or tracking.
- **Optional encryption.** With the passphrase lock on, readings are encrypted using AES-GCM-256, with a key derived from your passphrase by PBKDF2-SHA-256 (600,000 iterations). The passphrase is never stored, so a forgotten passphrase can't be recovered. While locked, only your check day and the dates of your last check, notification and export stay readable, so reminders keep working.
- **Exports are plain files.** CSV and JSON exports are not encrypted. With the lock on, the app also offers an encrypted backup.

## Use it with an AI assistant

A browser assistant (for example Claude in Chrome) can run your weekly check with you. Point it at the quick-entry screen:

**https://martinbrose.github.io/uk-credit-score-tracker/#agent**

It's one small screen: when the check is due, the latest scores with their week and four-week changes, three boxes and a Save button. The assistant asks you for the three scores in one message, enters them and reads back the summary. It never signs in to Experian, ClearScore or Credit Karma; you read the numbers off your own accounts. You can undo its last entry on the same screen.

Instructions for assistants are in [`llms.txt`](llms.txt). A check through this screen reads about 300 tokens of page text, against about 2,000 through the normal pages.

**Tools for your browser's built-in assistant (WebMCP).** Browsers that support [WebMCP](https://webmachinelearning.github.io/webmcp) let a page offer its own tools to the browser's assistant. Under **Reminders & data → AI assistants** you can switch on three: `get_status` (due date, latest scores and changes), `get_history` (recent weeks as CSV) and, if you allow saving, `record_check`. Every save shows you a confirmation on the page first, and nothing is saved if you don't confirm within two minutes. The tools are off by default, off whenever the tracker is locked, and never include your notes. WebMCP is still a draft: Chrome is testing it behind a flag.

- **What the assistant reads goes to its provider.** The page itself still sends nothing, but anything your assistant reads is sent to the AI service behind it.
- **The lock stays with you.** If the passphrase lock is on, the screen shows only "Locked" until you unlock it yourself in the full tracker. No assistant should ever ask you for the passphrase.
- **Same data as this website.** The assistant sees the readings stored for this site in this browser. Readings kept in the Claude version or the desktop app are separate; export them and import them here if you want an assistant to use them.

## Keep a backup

Browser storage can be cleared, so the app offers a backup after each check:

- clearing your browsing data deletes your readings
- private windows don't keep anything
- Safari may delete a site's data after 7 days of browsing without visiting it

You can see where your data is kept, and whether the browser has protected it from clearing, under **Reminders & data → Storage & backup**.

## Run it yourself

The whole app is one self-contained file, `index.html`. To run your own copy, serve it from a local web server rather than opening the file directly, for example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. The encryption features need a secure context, which `localhost` and HTTPS both provide.

## Security

- **No third-party code at runtime.** React and ReactDOM 18.3.1 are inlined, byte-for-byte identical to the official npm builds:
  - `react.production.min.js`: `sha384-DGyLxAyjq0f9SPpVevD6IgztCFlnMF6oW/XQGmfe+IsZ8TqEiDrcHkMLKI6fiB/Z`
  - `react-dom.production.min.js`: `sha384-gTGxhz21lVGYNMcdJOyq01Edg0jhn/c22nsx0kyqP0TxaV5WVdsSH1fSDUf5YJj1`
- **No server.** No account and no data sent anywhere.
- **Reporting problems.** See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## Where the bands come from

- Experian (0–1,250): [What is a good credit score?](https://www.experian.co.uk/consumer/guides/good-credit-score.html)
- TransUnion (0–710): [Old and new credit score bands](https://www.transunion.co.uk/consumer/new-credit-score). TransUnion has announced a new 0–999 score, but Credit Karma still shows the 0–710 one, so the app uses that until Credit Karma switches.
- Equifax (0–1,000): [ClearScore, What is a good or bad credit score?](https://www.clearscore.com/learn/credit-score-and-report/what-is-a-good-or-bad-credit-score). Equifax's own pages don't list the cut-offs.

Providers can change their bands. If yours shows something different, go by the provider.

## Not financial advice

This app is not financial advice. Lenders use their own criteria, not these scores.

Experian, TransUnion, Equifax, ClearScore and Credit Karma are trademarks of their respective owners. This project isn't affiliated with or endorsed by them.

## Licence

© 2026 Martin Brose. Released under the [MIT Licence](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Built with Claude.
