# Tally — Privacy Policy (GitHub Pages)

Standalone static Privacy Policy webpage for **Tally — Offline Personal Credit & Debit Ledger** (`in.mollick.tally`), ready to publish on **GitHub Pages** and link in **Google Play Console**.

## Files Included

- `index.html` — Play-Console-compliant, semantic HTML5 Privacy Policy with structured JSON-LD metadata and zero external scripts/fonts.
- `styles.css` — Responsive, WCAG-accessible stylesheet with automatic light and dark mode (matching Tally's dark charcoal Material 3 palette).
- `favicon.svg` — Tally's geometric 3-bar icon.
- `robots.txt` — Allows search engines and AI crawlers to index the page.
- `.nojekyll` — Tells GitHub Pages to serve files directly without Jekyll processing.

## Publish Only This Folder to a New GitHub Repo

1. Create a new **public** repository on GitHub (for example, `tally-privacy-policy`).
2. From inside this `privacy-policy/` directory, push only these files:

```bash
cd privacy-policy
git init -b main
git add .
git commit -m "Add Tally privacy policy for Google Play"
git remote add origin https://github.com/<your-username>/tally-privacy-policy.git
git push -u origin main
```

3. On GitHub, open **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save**.
4. Wait ~1–2 minutes for deployment, verify the live HTTPS URL opens cleanly:
   ```text
   https://<your-username>.github.io/tally-privacy-policy/
   ```
5. Paste that URL into **Google Play Console → App content → Privacy policy**.
