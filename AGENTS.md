# Rules for Adding a New Privacy Policy Page

## Repo Structure

Each app gets its own subfolder named after the app's slug:

```
python-js-policies/
└── <app-slug>/
    └── index.html
```

Example:
```
python-js-policies/
└── fin-calc-privacy/
    └── index.html
```

The folder name becomes part of the URL:
```
https://pythonjsorg.github.io/python-js-policies/<app-slug>/
```

---

## Naming Convention

- Folder name: lowercase, hyphen-separated, always suffixed with `-privacy`.
  - Good: `fin-calc-privacy`, `loan-emi-privacy`, `budget-tracker-privacy`
  - Bad: `FinCalc`, `fin_calc`, `fincalc`, `fin-calc`

---

## Before Creating a New Page

Always confirm the following with the user:

1. **App name** — exact name as it appears on the Play Store
2. **Package ID** — e.g. `org.pythonjs.appname`
3. **Developer name** — always `PythonJs Org` unless told otherwise
4. **Contact email** — always `kumarpinku494@gmail.com` unless told otherwise
5. **Data collected** — ask explicitly:
   - Does the app collect any personal data?
   - Does it use Firebase Analytics or Crashlytics?
   - Does it show AdMob ads?
   - Does it require internet / account / login?
6. **Effective date** — use today's date

---

## Page Template Rules

- Copy the structure from `fin-calc-privacy/index.html` as the base template.
- Always include these sections:
  - Intro (who built it, free app)
  - Information Collection and Use
  - Children's Privacy
  - Changes to This Privacy Policy
  - Contact Us
- **Only add** Log Data, Cookies, Service Providers, Third-party links **if the app actually uses them**.
- **Never add** sections that don't apply to the app.
- Effective date appears **once only** in the header — do not repeat it at the bottom.
- Developer name: `PythonJs Org`
- Contact email: `kumarpinku494@gmail.com`

---

## Offline / No-Data Apps

If the app collects no personal data:

- State clearly: *"We do not collect or store any personal details of our users."*
- Add: *"The app functions entirely offline and does not require an account, login, or internet connection."* — if applicable.
- Do NOT include Log Data, Cookies, Service Providers, or third-party SDK sections.

---

## Git Rules

- Commit message format: `Add privacy policy for <App Name>`
- Never commit to `main` directly if a remote already exists — push and let GitHub Pages deploy.

---

## After Adding a Page

- Verify the file is at: `<app-slug>-privacy/index.html`
- Update `README.md` to add the new app to the published pages table.
- Push to `main` — GitHub Pages deploys automatically.
