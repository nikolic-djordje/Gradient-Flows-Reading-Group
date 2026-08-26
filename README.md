# Reading Seminar Website

A single-page site with three tabs: **Home**, **Past Speakers**, and **Join the List**. No build tools, frameworks, or server needed — it's one HTML file.

## Put it on GitHub Pages (free hosting)

1. On GitHub, create a new repository — e.g. `reading-seminar-site`.
2. Upload `index.html` from this folder into the repository (use "Add file" → "Upload files" on the repo's page, or push it if you use git).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
5. Wait a minute, then your site will be live at:
   `https://YOUR-USERNAME.github.io/reading-seminar-site/`

Any time you edit `index.html` on GitHub and commit, the live site updates automatically within a minute or two.

## Editing the content

Everything you'll want to change is marked with an `EDIT:` comment inside `index.html`. Open the file (on GitHub, click the pencil/edit icon) and use Ctrl+F / Cmd+F to jump to each:

- **`EDIT: seminar info`** — the seminar's name, tagline, and meeting time/location, near the top of the `<body>`.
- **`EDIT: speaker card`** — each past speaker is one `<article class="card"> ... </article>` block. To add a new speaker, copy a whole block (from `<article class="card">` to `</article>`), paste it above the others, and change the number, date, title, name, and note. To remove one, delete its block.
- **`EDIT: google form link`** — replace the placeholder URL with your real Google Form link (see below).

## Setting up the Google Form for sign-ups

1. Go to [forms.google.com](https://forms.google.com) and create a new form with two fields: **Name** and **Email**.
2. Click **Send** (top right), then click the link icon to get a shareable URL. Optionally click "Shorten URL" — this gives you a clean `https://forms.gle/...` link.
3. Paste that link into `index.html` in place of `https://forms.gle/REPLACE-WITH-YOUR-FORM-LINK`.
4. To see who has signed up, open your form in Google Forms and click the **Responses** tab (you can also link it to a Google Sheet from there).

## Previewing changes before publishing

Just open `index.html` directly in a web browser (double-click it) to see how it looks — no server needed.
