# fitsense-legal

Public legal pages for the AI FitSense app (Privacy Policy, Terms of
Service, account-deletion instructions), served with GitHub Pages.

These files are generated. The Privacy Policy and Terms pages are built from
`PRIVACY_POLICY.md` and `TERMS_OF_SERVICE.md` in the main (private) app repo.
Edit those there, regenerate, and copy this folder again. Do not edit the
HTML here by hand, except `delete-account.html`, `style.css` and `favicon.svg`.

## Publish it (one time, about 5 minutes)

GitHub Pages on a free account needs a **public** repository, so these pages
live in their own small public repo, separate from the private app repo.

1. On github.com click **New repository**.
   - Name: `fitsense-legal`
   - Visibility: **Public**
   - Leave "Add a README" unticked (this folder already has one).
   - Click **Create repository**.
2. Upload the files. Easiest, no command line:
   - On the new repo's page click **uploading an existing file**.
   - Drag in the **contents** of this folder (`index.html`,
     `privacy-policy.html`, `terms.html`, `delete-account.html`,
     `style.css`, `favicon.svg`, `README.md`), not the folder itself.
   - Click **Commit changes**.

   Or with git, from inside this folder:
   ```
   git init -b main
   git add .
   git commit -m "Legal pages"
   git remote add origin https://github.com/Omjadhav30/fitsense-legal.git
   git push -u origin main
   ```
3. Turn on Pages: repo **Settings** -> **Pages** -> under **Build and
   deployment** set **Source** to **Deploy from a branch**, **Branch** to
   `main`, folder `/ (root)`, then **Save**.
4. Wait a minute or two, then refresh the Pages settings screen. It shows the
   live address. It should be:
   - https://omjadhav30.github.io/fitsense-legal/privacy-policy.html
   - https://omjadhav30.github.io/fitsense-legal/terms.html
   - https://omjadhav30.github.io/fitsense-legal/delete-account.html

   (GitHub lowercases the username in the address. The Pages settings screen
   shows the exact one; use that if it differs.)
5. Open all three links in a browser and check they load.

## Where to use the links (Google Play Console)

- **Privacy policy URL** (Store listing / App content): the
  `privacy-policy.html` address.
- **Account deletion link** (Data safety form, "Delete account URL"): the
  `delete-account.html` address.

## Updating later

In the main app repo, edit `PRIVACY_POLICY.md` / `TERMS_OF_SERVICE.md`, then
from `backend/` run `python -m app.scripts.build_legal_pages`, then copy the
changed files from `fitsense-legal/` into the public repo and commit there.
Also keep `app/assets/legal/` in sync (a test checks this).
