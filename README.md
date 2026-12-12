<div align="center">

# 📸 Insta Memories

### Your Instagram chats, beautifully readable again — privately, in your browser

View your Instagram **Download Your Information** export locally: old chats, likes and memories from one file, with **no upload, no account and no server handling your data**.

*Purani chats, likes aur memories — ek hi file se, bina upload kiye.*

[![Live demo](https://img.shields.io/badge/live_demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white)](https://abhi7849.github.io/insta-memories/)
[![Privacy: local only](https://img.shields.io/badge/privacy-local_only-7c3aed?style=for-the-badge&logo=shield&logoColor=white)](#-privacy--security)
[![No upload](https://img.shields.io/badge/upload-none-ea4aaa?style=for-the-badge)](#-privacy--security)
[![JavaScript](https://img.shields.io/badge/JavaScript-single_file-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)](index.html)
[![Licence](https://img.shields.io/github/license/Abhi7849/insta-memories?style=for-the-badge)](LICENSE)

**[▶ Open the live viewer](https://abhi7849.github.io/insta-memories/)** · [How to use it](#-usage) · [Privacy & security](#-privacy--security) · [FAQ](#-faq)

</div>

---

## ✨ Features

- 🗓️ **Browse by month and year** — jump straight to chats from any period instead of scrolling through raw JSON or HTML files.
- 👤 **Names and profile pictures** — participants are shown with their names and profile pictures where present in the export.
- 💬 **Text and media together** — messages and media from the export are rendered in a familiar chat-style view.
- 🎬 **Reels as placeholders** — shared reels/posts are shown as a placeholder instead of loading remote content.
- 📦 **Flexible input** — drag and drop the export ZIP, select multi-part ZIPs together, or open the JSON/HTML files or the whole extracted folder. JSON gives the cleanest chat view; HTML exports also work.
- 🌐 **English + Hinglish interface** — switch the viewer's language with one tap.
- 🧩 **Single-file viewer** — the whole app is one [`index.html`](index.html). No build step, no installation, no account.
- 🔐 **PIN lock, auto-lock and wipe** — lock the viewer, let it auto-lock when you switch tab/app, and wipe loaded data from memory when you are done.

## 🖼️ Screenshots — what you will see

> No screenshot containing real chats is included in this repository — deliberately, for privacy. Here is what each screen looks like; screenshots made with sample/demo data are welcome via pull request.

| Screen | Description |
| --- | --- |
| **Landing / drop zone** | A dark, gradient-accented page with the Insta Memories logo, an English/Hinglish language toggle, and a large dashed drop area: *“Drop your Instagram data file here”*, with buttons to choose a ZIP/JSON/HTML file or a whole folder. |
| **Three-step guide** | Cards below the drop zone walk you through requesting your data on Instagram, choosing **JSON + All time**, and dropping the ZIP into the viewer. |
| **Privacy card** | A shield card explains that your data never leaves the device, the CSP protection, the optional PIN lock, auto-lock and wipe. |
| **Chat view** | After opening an export, chats are browsable by month/year with participant names and profile pictures, text messages and media in a chat-style layout, and placeholders for reels/shared posts. |

## 🚀 Usage

1. **Request your data on Instagram** — Instagram app → **Settings → Accounts Centre → Your information and permissions → Download your information** → choose your account.
2. **Choose JSON + All time** — select **JSON** as the format (HTML also works, but chats look cleanest in JSON) and keep the date range **All time** so everything old is included.
3. **Open the viewer** — go to the [live viewer](https://abhi7849.github.io/insta-memories/), or clone this repository and open `index.html` in a modern browser:

   ```bash
   git clone https://github.com/Abhi7849/insta-memories.git
   cd insta-memories
   # then open index.html in your browser
   ```

4. **Drop your export in** — drag and drop the ZIP (or choose the file/folder). Got the export in several ZIP parts? Select **all parts together** (hold Ctrl/Cmd), otherwise you will see only one part's chats. A big ZIP may take a little time to open.
5. **Browse your memories** — switch month/year to see chats from any time.

> **Note:** a chat that was permanently deleted from Instagram does not appear in the data file either. This viewer shows exactly what is inside your downloaded file.

## 📱 See it on your phone too

You do not need a computer — the viewer works on your phone as well:

1. **Open this page on your phone** — open the [live viewer](https://abhi7849.github.io/insta-memories/) in your phone's browser.
2. **Download the ZIP on your phone** — when Instagram sends the download link, download the export ZIP on the phone itself.
3. **Choose the file** — tap **Choose ZIP / JSON / HTML file** and pick the ZIP from your downloads. It opens right there on the phone — nothing is uploaded.
4. **Browse with the bottom tabs** — once it opens, the phone view gets Instagram-style bottom tabs, so you can move around just like the app.
5. **Optional: add it to your home screen** — in the browser menu, choose **Add to Home screen** to keep Insta Memories one tap away, like an app.

## 🔒 Privacy & security

Your Instagram export is some of your most personal data. Insta Memories is built so that it stays yours:

- **Local only** — your export is parsed inside your browser and is never uploaded. There is no account, no analytics and no server receiving your chats.
- **Content Security Policy (CSP)** — the page sets `connect-src 'none'`, so the browser itself blocks fetch/XHR/beacon-style sending of your data to the internet. Media is shown from local `blob:` URLs created from your own file.
- **XSS escaping** — message and profile content from the export is escaped before display, so crafted content in a file cannot inject markup into the page.
- **ZIP limits** — archive size, entry-count and uncompressed-size limits guard against malicious or oversized ZIP files.
- **PIN lock (AES-256)** — after the file opens, the **PIN / Privacy** button offers an optional PIN lock; locking encrypts the loaded data and only the correct PIN opens it.
- **Auto-lock and wipe** — switching tab/app auto-locks the screen, and **Wipe data** clears everything from memory.
- **No personal data in this repo** — the [`.gitignore`](.gitignore) ignores Instagram exports and personal data. Never commit your export, extracted media or chat files to this or any public repository.

**Honest caveats:** the page itself loads a font and the JSZip library from public CDNs when it opens (your export data is not sent to them), and, as with any web page, you should only run code you trust — the full source is the single readable [`index.html`](index.html), so you can review it before use. Only open exports that are yours, or that you have permission to view.

## ❓ FAQ

**Does Insta Memories upload my chats anywhere?**
No. The file opens inside your browser only, and the CSP (`connect-src 'none'`) blocks the page from sending data out.

**JSON or HTML export — which should I choose?**
JSON. HTML exports also open, but chats look cleanest in JSON. Keep the date range on **All time**.

**Can it recover deleted chats?**
No. If a chat was permanently deleted from Instagram, it is not in the export file, so no viewer can show it.

**My export came in several ZIP parts. What do I do?**
Select all the parts together (hold Ctrl/Cmd) when choosing files, so the viewer can combine them.

**Do I need to install anything?**
No — open the [live viewer](https://abhi7849.github.io/insta-memories/) or the single `index.html` file in a modern browser.

## 🛠️ Built with

- Plain **HTML, CSS and JavaScript** in a single file — no framework, no build step
- [JSZip](https://stuk.github.io/jszip/) for reading the export ZIP in the browser
- Hosted on **GitHub Pages**

## 🤝 Contributing

Issues and pull requests are welcome — bug reports, export-format edge cases, translations, accessibility improvements, and screenshots made with **sample/demo data only** (never real chats). Please never attach a real Instagram export to an issue or pull request.

## 📄 Licence

MIT — see [LICENSE](LICENSE).

---

<div align="center">

Made for reliving old conversations — privately. 💜

*Insta Memories is an independent open-source project and is not affiliated with Instagram or Meta.*

</div>
