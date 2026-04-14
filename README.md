# Privacy & Terms Site

Static pages for Ads Uploader FB App compliance.

## Deploy to GitHub Pages

### Option 1: Separate repo (recommended — simpler)

```bash
cd privacy-site
git init
git add .
git commit -m "Initial privacy & terms pages"
gh repo create ads-uploader-privacy --public --source=. --remote=origin
git push -u origin main
```

Then enable GitHub Pages:
1. Go to repo Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)**
4. Save

Your URLs will be:
- `https://<your-username>.github.io/ads-uploader-privacy/` (Privacy Policy)
- `https://<your-username>.github.io/ads-uploader-privacy/terms.html` (Terms)

### Option 2: GitHub Pages from main app repo

If you want to host it alongside the main app:

1. In main repo Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: **main** / folder: **/privacy-site** (if GitHub lets you pick subfolder)

Or use a GitHub Action to deploy just this folder.

## Before publishing

Update these in both HTML files:
- Replace `vadym@example.com` with your real contact email
- Update the "Last updated" date if you modify the content

## Use in Facebook App

Paste the Privacy Policy URL into:
- Meta Developers Dashboard → App Settings → Basic → **Privacy Policy URL**
- Also **Terms of Service URL** (if required)
