# Tx Chart SOP Helper: Albany

**Live tool:** https://supplychainengineer.github.io/What-to-do-/

A one-page tool for practice staff during the Tx chart migration. Staff speak, type or tap, and it tells them (on screen and out loud) where to put Tx notes.

| Type | Tx notes in |
|---|---|
| New patients | Berry Studio |
| Active patients: scheduled this week | Berry Studio |
| Active patients: scheduled for an upcoming week | Ortho2Edge |
| Scheduled inactive: current week | Berry Studio |
| Scheduled inactive: upcoming weeks | Ortho2Edge |
| Obs: scheduled in current week | Berry Studio |
| Obs: scheduled for an upcoming week | Ortho2Edge |
| Inactive | Ortho2Edge |
| Emergency / unscheduled | Ortho2Edge |

## Using it
- **Voice:** tap the mic and say the patient type and when they're scheduled, e.g. "active patient on Thursday", "obs next week", "scheduled inactive December 20th", "new patient", "emergency walk-in". If you leave something out, it asks a follow-up question and listens again. Works in Chrome, Edge and Safari.
- **Typed:** the box under the mic understands the same phrases.
- **Buttons:** pick the patient type, then (if needed) current week, upcoming week, or a date.

Weeks run Monday to Sunday. A date before this week shows "Check with your lead". Everything runs in the browser; no patient data is stored or sent anywhere.

## Changing the rules
Edit `PLATFORMS`, `TYPES` and `WEEK_STARTS_ON` at the top of the `<script>` in `index.html`.

## Deploying to GitHub Pages
1. Merge to `main`.
2. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`.

Voice input needs HTTPS, which GitHub Pages provides.
