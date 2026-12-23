# Bilingual Subtitles

A bilingual (English and Vietnamese) subtitle viewer for learning English from films.

**Open the app:** [phihung0131.github.io/bilingual-subtitles](https://phihung0131.github.io/bilingual-subtitles/)

## Web app

Open the app, or `index.html` locally, then choose a JSON file or drag one in.

- Reopen earlier files, which are saved in your browser
- Search, and hide English or Vietnamese lines (click a line to reveal it)
- Listen to the pronunciation, and star lines to review

File format:

```json
[{ "idx": 1, "src": "Hello.", "tr": "Xin chào." }]
```

To add a film to the site, put its JSON file in `data/`, add the file name to `data/index.json`, then commit and push.

## Browser extension (Chrome, Edge)

The extension downloads subtitles from a page that lists them.

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select the `extension` folder.
3. Open the page with the subtitles, click the extension icon, then click **Tải phụ đề** (Download subtitles).

Keep **Hỏi nơi lưu** (Ask where to save) on to choose the folder.
