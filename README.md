# Patio Compliance Checker

Internal tool for Wanneroo Patios. Checks a patio size against the engineering
span tables and reports whether it is covered, which members are required, and
exactly which table cell in the engineering each result comes from.

The site is served by GitHub Pages from this repo. `index.html` is the whole
application, encrypted with AES-256-GCM — the password is not stored in the file.

To update: replace `index.html` and commit. The live site follows within a minute.

The tool is also embedded in the CFBA client portal (`cfba-client-portal` repo)
at `/tools/checker` — the portal holds the same encrypted payload and unlocks
it server-side for signed-in clients. After updating `index.html` here, refresh
the portal's copy too:

```bash
cd ../cfba-client-portal
node scripts/import-checker.mjs ../engineeringchecker/index.html
```

then commit the changed `lib/checker-payload.json`. If you re-encrypt under a
new password, update `CHECKER_PASSWORD` on Vercel to match.
