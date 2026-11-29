# Saksham Raj — Portfolio

Plain HTML, CSS and JavaScript. No build step, no dependencies (fonts load from Google Fonts).

```
index.html  about.html  projects.html  experience.html  recognition.html  contact.html
css/style.css   js/main.js   js/config.js
assets/Saksham_Raj_CV.pdf
apps-script/Code.gs
```

Open `index.html` to preview (or run `python3 -m http.server`). To publish, upload the folder to GitHub Pages, Netlify, Vercel, etc.

## Contact form → Google Sheet

The form posts to a small Google Apps Script that you own (a static site cannot write to a Sheet by itself).

1. Open your spreadsheet → **Extensions → Apps Script**. Replace everything with `apps-script/Code.gs`. Save.
2. In the function dropdown pick **`authorizeAndTest`** and click **Run**. Approve the permission prompt
   (*Advanced → Go to project → Allow*). A test row must appear in the sheet. **If it doesn't, nothing else will work** —
   the Execution log tells you why (wrong spreadsheet ID, no edit access to the sheet, etc.).
3. **Deploy → New deployment → Web app** → *Execute as:* **Me**, *Who has access:* **Anyone** → Deploy. Copy the `/exec` URL.
4. Paste the URL in `js/config.js` → `FORM_ENDPOINT`.
5. Open the `/exec` URL in a private/incognito window. It must show **Contact form endpoint is live.**
   If it asks you to sign in, the access setting is wrong (step 3).
6. Send a message from `contact.html`.

### Troubleshooting
| Symptom | Cause |
|---|---|
| Nothing appears, `/exec` asks for Google sign-in | Access was not set to **Anyone** |
| `authorizeAndTest` runs but no row | Wrong sheet ID, or your Google account has no edit access to that sheet |
| Worked once, stopped after editing `Code.gs` | Redeploy: **Manage deployments → pencil → New version** |
| URL ends in `/dev` | That's the test URL; use the `/exec` URL |
| Form says "not connected" | `FORM_ENDPOINT` in `js/config.js` is still empty |

## Project previews
The big visuals on the Projects page are original SVG illustrations (no screenshots). To use a real screenshot instead, replace the
`<svg class="art …">` inside a project's `.plate-art` with `<img src="assets/your-shot.png" alt="…">`.

## Editing content
All text lives in the HTML files and comes from your CV and repo READMEs.
