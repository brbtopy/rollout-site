# rollout-site

The public website for **RollOut**, a tow-truck app for Ghana run by RollOut
Assist Ltd. Served via GitHub Pages at **https://brbtopy.github.io/rollout-site/**.

It also gives the app the public pages that the Google Play listing and Data
safety form require: a Privacy Policy and an account/data deletion page that
work without installing the app. The app's source lives in a separate (private)
repository; only these public pages live here.

| Page | File |
| --- | --- |
| Homepage | `index.html` |
| For tow drivers | `drivers.html` |
| Support & company details | `support.html` |
| Privacy Policy | `privacy.html` |
| Terms of Service | `terms.html` |
| Account & data deletion | `account-deletion.html` |

Plain HTML with one shared stylesheet (`styles.css`); no build step. Every page
repeats the same header and footer, so a change to either must be made in all
six files.

- **Font:** Plus Jakarta Sans, self-hosted in `fonts/` (SIL Open Font License
  1.1, see `fonts/OFL.txt`), so the site loads nothing from other servers.
- **Photo:** `hero.jpg` is a crop of "DongFeng tow truck, Korle-Klottey" by
  Matti Blume, Wikimedia Commons, CC BY-SA 4.0, with the two Ghana Police
  crests on the truck blurred so the site does not look police-linked --
  credited on the homepage as "cropped and edited".

Contact: **devs.rollout@gmail.com** (support open 24/7). No phone number is
published on purpose.

> The legal pages are working drafts and should be reviewed by counsel for Ghana
> before they are relied on. Keep them in sync with the in-app Legal screens.
