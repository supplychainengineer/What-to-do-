# Tx Chart: Which Platform?

A one-page tool for practice staff during the Tx chart migration. Staff speak or tap, and it tells them (on screen and out loud) which platform to enter the data in.

| Situation | Platform |
|---|---|
| Scheduled for this week | Berry Studio |
| Scheduled for next week or any later date | Berry Studio |
| Emergency / unscheduled (walk-in, not on the schedule) | Ortho2Edge |

## Using it
- **Voice:** tap the mic and say things like "Thursday", "next Tuesday", "December 20th", "tomorrow", "12/15" or "emergency walk-in". Works in Chrome, Edge and Safari (the browser asks for microphone permission the first time).
- **Buttons:** This week / Next week or later / Emergency.
- **Date picker:** enter the appointment date.

Weeks run Monday to Sunday. A date before this week shows "Check with your lead".

Everything runs in the browser. No patient data is stored or sent anywhere.

## Changing the rules
Edit the `CONFIG` block at the top of the `<script>` in `index.html`: the platform for each case and `weekStartsOn` (0 = Sunday, 1 = Monday).

## Deploying to GitHub Pages
1. Merge to `main`.
2. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`. The URL appears in the workflow run and under Settings → Pages.

Voice input needs HTTPS, which GitHub Pages provides.
