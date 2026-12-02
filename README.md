# Pin Manager Studio — GitHub Pages Site

A static site hosting the **privacy policy** (required for the Pinterest API
app submission) and a small landing page. Built to be published on **GitHub
Pages** so it has a real, publicly accessible URL.

## Files

- `index.html` — landing page with links to the privacy policy
- `privacy-policy.html` — the privacy policy (this is the URL you paste into
  the Pinterest Connect App form)

## How to publish (2 options)

### Option A — GitHub web interface (no code needed)

1. **Create a repository** on GitHub:
   - Go to <https://github.com/new>
   - Name it something like `pin-manager-site`
   - Leave "Add a README" **unchecked** (we'll upload the files)
   - Click **Create repository**

2. **Upload the files:**
   - On the new repo page, click the green **`Add file`** button → **Upload files**
   - Drag in both `index.html` and `privacy-policy.html` (and this `README.md`)
   - Click **Commit changes**

3. **Enable GitHub Pages:**
   - Click **Settings** → **Pages** (in the left sidebar)
   - Under **Source**, set the branch to **`main`** and the folder to **`/ (root)`**
   - Click **Save**
   - Wait ~1 minute, then GitHub shows your live URL at the top, e.g.:
     `https://<your-username>.github.io/pin-manager-site/`

4. **Use it:** paste that URL + `/privacy-policy.html` into the
   **"Link to Privacy policy"** field of the Pinterest Connect App form.
   - Full privacy policy URL:
     `https://<your-username>.github.io/pin-manager-site/privacy-policy.html`

### Option B — Git command line (if you have git installed)

```bash
# from this folder
git init
git add .
git commit -m "Initial site"

# add your GitHub remote (replace with your repo URL)
git remote add origin https://github.com/<your-username>/pin-manager-site.git
git branch -M main
git push -u origin main
```

Then enable Pages in **Settings → Pages** as described in Option A.

## Notes

- GitHub Pages sites are public — that's required, since Pinterest must be able
  to reach the privacy policy URL.
- No personal data is hosted here; it's just static HTML.
- Once live, the privacy policy URL never changes, so you can use it for your
  Pinterest app and any future apps.
