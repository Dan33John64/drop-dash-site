# Drop Dash web pages

Public pages for the Drop Dash app for iPhone and iPad, served by GitHub Pages:

- **Privacy policy:** <https://dan33john64.github.io/drop-dash-site/privacy.html> (App Store Connect's Privacy Policy URL)

Each page is one self-contained HTML file (inline CSS, no scripts, outside fonts or trackers), so there's no build
step. `.nojekyll` makes GitHub Pages serve the files exactly as they are.

## Keeping it true

The privacy policy describes how the app handles data: the age question, Google AdMob ads and their settings for each
age group, the tracking prompt for adults, reminders made on the device, and progress stored only on the device. Update
it, and its "Last updated" date, whenever any of that changes (another ad network, analytics, Game Center, a new SDK),
together with the app's privacy manifest and its App Privacy answers in App Store Connect.

Changes go through a short-lived branch and a pull request into `main`; GitHub Pages republishes `main` a minute or two
after a merge.
