# Skin Infection Tracker

A private record of skin infections (locations on a body map, timeline, photos, progress notes,
medications and test results) for hospital/GP appointments.

**All records stay on the device.** The files in this folder are only the app itself; hosting them
online does not upload any of your data.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets the phone install it as an app (name, icon, colours) |
| `sw.js` | Offline cache so it opens with no signal |
| `icons/` | Home Screen icons |

## On a PC

Double-click `index.html`. (Offline install isn't needed — it's already a local file.)

## On iPhone / iPad (installable, works offline)

iOS can only install web apps from a web address (https), so upload this folder to a free static host once:

**Option A – Netlify Drop (no account needed to try, ~1 minute)**
1. Go to https://app.netlify.com/drop on your PC.
2. Drag the whole `skin-tracker` folder onto the page.
3. You get an address like `https://something.netlify.app` (claim the site with a free account to keep it permanently).

**Option B – GitHub Pages**
1. Create a GitHub repository and upload the contents of this folder.
2. Settings → Pages → deploy from the `main` branch.
3. Your address is `https://<username>.github.io/<repository>/`.

Then on the iPhone:
1. Open the address in **Safari** (not Chrome — only Safari can add to Home Screen on older iOS).
2. Tap **Share → Add to Home Screen**.
3. Open it from the Home Screen icon. From now on it works offline.

> **Important:** the Home Screen app has its *own* storage, separate from the Safari tab.
> Enter records in the installed app, not in Safari. To move data between devices use
> **Backup & data → Export** (Save to Files / AirDrop) and **Import** on the other device.

## Updating the app

If you change `index.html`, also change `VERSION` in `sw.js` (e.g. `skin-tracker-v2`) and re-upload.
Installed apps pick up the new version the next time they are opened online (then once more to apply).
Your records are not affected by updates.

## Backups

The backup `.json` file contains your photos and medical notes **unencrypted** — store it
somewhere private (e.g. your own iCloud Drive / OneDrive), and don't email it unnecessarily.
