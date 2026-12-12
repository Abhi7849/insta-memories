# Insta Memories

View your Instagram **Download Your Information** export locally in your browser — no upload, no server, no account.

> **Status:** repository scaffold (README, MIT licence and `.gitignore`). The `index.html` viewer will be added separately. No personal data is included in this repository.

## What it does

- Opens an Instagram Download Your Information export (ZIP) entirely on your device.
- Browses chats grouped by month and year.
- Shows participant names and profile pictures where present in the export.
- Renders text messages and media from the export.
- Shows reels/shared posts as a placeholder instead of loading remote content.

## Privacy and security

- **Local only:** your export is parsed in the browser and is never uploaded.
- **Content Security Policy (CSP):** blocks network exfiltration of your data.
- **XSS escaping:** message and profile content from the export is escaped before display.
- **ZIP limits:** archive size, entry count and uncompressed-size limits guard against malicious or oversized ZIP files.
- **Lock and wipe:** lock the viewer and wipe loaded data from memory when you are done.

## Usage

1. Request and download your data from Instagram via **Download Your Information** (JSON format).
2. Open `index.html` locally in a modern browser (once added to this repository).
3. Select your export ZIP file and browse your chats by month/year.

Never commit your export, extracted media or chat files to this or any public repository — see `.gitignore`.

## Licence

MIT — see [LICENSE](LICENSE).
