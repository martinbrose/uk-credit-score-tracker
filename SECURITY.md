# Security policy

## Reporting a vulnerability

Please report security problems privately through GitHub: open the **Security** tab of this
repository and choose **Report a vulnerability**. Don't open a public issue for a security
problem.

Include what you found, how to reproduce it, and which browser and version you used. You'll
get a reply as soon as possible. Only the latest version on the `main` branch is supported.

## Security model

The app is a single static page with no server and no accounts.

**What it does**

- Stores readings only in the browser's storage for this site (or in the Claude desktop app)
  on the user's device.
- Makes no network requests. The GitHub Pages copy enforces this with a Content Security
  Policy: `default-src 'none'`, `connect-src 'none'`, `form-action 'none'`, `base-uri 'none'`.
  The only way anything leaves the page is when the user clicks a provider's link.
- Loads no third-party code at runtime. React and ReactDOM 18.3.1 are inlined unchanged from
  the npm packages; their SHA-384 hashes are in the README.
- Shows all user-entered text as text, never as markup, and escapes spreadsheet formulas in
  CSV exports.
- Optionally encrypts readings at rest with AES-GCM-256, using a key derived from the user's
  passphrase by PBKDF2-SHA-256 (600,000 iterations, 16-byte random salt, fresh 12-byte IV for
  every save). The key is never stored and can't be read out of memory.

**What it doesn't protect against**

- Anyone using the app while it is unlocked, or malware on the device.
- Unencrypted CSV and JSON exports, or copies left in clipboard history.
- Weak passphrases (12 characters minimum; three or four random words are suggested).
- Browser storage being cleared. Users should keep backups.

**Out of scope**

The provider websites and apps (Experian, Credit Karma, ClearScore), and the security of the
user's own device and browser.
