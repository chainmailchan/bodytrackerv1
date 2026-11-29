# Body Tracker

A personal body tracker for iPhone and iPad, built as a web app and hosted on GitHub Pages.

## What it does so far

- **Body map.** Front and back sketches with tappable muscle zones. Pick a muscle from the list to zoom in, then tap it to log.
- **Logging.** Side (left, both, right), day, exercise, sets, reps and weight in kg, plus a soreness switch.
- **Status colours.** Red is trained today, orange is 1 to 2 days ago, green is 3 to 6 days ago, grey with a dashed outline is 7 days or more. Sore muscles are hatched.
- **Adjust zones.** Drag the corners of any zone. "Copy zones" exports them as text.

## Data

Everything you log is saved in the browser on the device you use. Nothing is sent anywhere, and nothing syncs between devices.

"Backup" saves one file with all entries, soreness and zone adjustments. Restoring it on another device either adds the missing entries or replaces everything there, which is also how to move data between iPhone and iPad.

## Files

- `index.html` holds the whole app: styles, the muscle list with its zones, and the logic.
- `sketch-front.jpg` and `sketch-back.jpg` are the body sketches, stored as line masks so they work in light and dark mode.
- `manifest.webmanifest`, `sw.js` and `icons/` make it installable to the home screen and usable offline.

## Install on iPhone or iPad

Open the site in Safari, tap Share, then "Add to Home Screen".
