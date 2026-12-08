# Squad Splitter

A one-page app for splitting a ~20-person hangout into groups by interest.
Everyone opens the same link, picks up to 3 activities in order, and optionally
names a buddy or marks themselves "I'm easy". One tap splits the group,
keeping buddies together and dropping activities that don't hit their minimum size.

No sign-in. Picks save automatically to a shared Firebase database.

## Files

- `index.html`: the whole app
- `config.js`: your Firebase settings (fill this in)
- `firestore.rules`: database rules to paste into Firebase

## 1. Set up Firebase (about 5 minutes, free)

1. Go to https://console.firebase.google.com and click **Create a project**. Analytics can be off.
2. In the left menu: **Build > Firestore Database > Create database**. Pick a location near you, start in **production mode**.
3. Open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
4. Go to **Project settings** (gear icon) > **Your apps** > the web icon `</>`. Register an app (any nickname, no hosting needed).
5. Copy the values from the `firebaseConfig` block it shows into `config.js`.

Open `index.html` in a browser to check: the yellow "this device only" banner should be gone.

## 2. Put it online

**GitHub Pages:** push this folder to a repo, then in the repo go to
**Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
The link appears there after a minute.

**Netlify / Vercel / Cloudflare Pages:** drag this folder onto their deploy page. No build step.

## Good to know

- Anyone with the link can add, edit or remove entries, and re-run the split. That's the trade-off for no sign-in. Share the link only with the group.
- To wipe everything after the hangout: Firebase console > Firestore > delete the `activities`, `people`, `plan` and `meta` collections.
- The free tier (50k reads / 20k writes per day) is far more than a 20-person hangout uses.
