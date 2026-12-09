# DentoSpark (MVP v1.0)

Dental second-opinion tool for dentists and gamified study hub for dental students.
For licensed dental professionals and dental students only: not for patient self-diagnosis.

**Live app:** `https://YOUR-USERNAME.github.io/dentospark/` (replace with your link once Pages is on)

## Publish on GitHub Pages

1. On github.com, click **+ → New repository**. Name it `dentospark`, choose **Public**, and click **Create repository**.
   (GitHub Pages is free for public repositories. A private repository needs a paid GitHub plan.)
2. On the new repository page, click **uploading an existing file**.
3. Open the unzipped `dentospark` folder, select **everything inside it** (the files *and* the `fonts` and `icons` folders), and drag it all onto the upload area.
   - On a Mac, press **Cmd + Shift + .** in Finder first so the hidden `.nojekyll` file is included too (helpful, not essential).
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
6. Wait 1–2 minutes and refresh the Pages settings: your link appears at the top (`https://YOUR-USERNAME.github.io/dentospark/`).
7. Open the link on your phone and tap **Install** (Android/desktop Chrome) or **Share → Add to Home Screen** (iPhone/iPad Safari).

Check that `index.html` sits at the top level of the repository, not inside a `dentospark/` subfolder;
otherwise the link shows a 404.

## Publishing an update

1. Edit the file on GitHub (pencil icon) or upload the changed file again.
2. **Always** also edit `sw.js` and change the `VERSION` value on line 4 (e.g. add `-2`).
   This makes installed copies show the **"New version ready → Update"** bar.
3. Commit. GitHub Pages republishes in about a minute.

## Editing content

All dental content is in labelled `<script type="application/json">` blocks near the bottom of `index.html`:
intake options, triage rules, protocols, flashcards, Tooth Tap prompts, Detective cases, Match decks,
and XP/ranks/badges. Keep each card/case `id` unchanged once live: saved progress is stored against those ids.

## Custom domain (optional)

Settings → Pages → **Custom domain**, enter e.g. `app.yourdomain.com`, then add the DNS record GitHub shows
at your domain provider and tick **Enforce HTTPS**.

## Privacy by design

- No accounts, analytics, cookies or server: drafts and progress stay in each user's browser (local storage).
- A Content-Security-Policy in each page only lets it load its own files, so it cannot send data anywhere.
- Attached images are re-encoded in the browser (file name and metadata removed).
- Note: because the repository is public, the app's code and content are visible to anyone. No user data is ever in the repository.

Not included in v1.0: appointment scheduling, calendars, bookings.
