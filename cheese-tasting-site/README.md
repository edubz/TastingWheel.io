# Cheese tasting card

A static website: no build step, no server code. Any static host can serve this folder as it is.

```
index.html              the whole app (HTML, CSS, JS in one file)
manifest.webmanifest    lets phones install it as an app
sw.js                   offline support
icons/                  home-screen and app icons
```

## Put it online (pick one)

**Netlify Drop (quickest, about 2 minutes)**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You get a live https:// link right away. Create a free account to keep it and rename the site.

**GitHub Pages (good if you want version history)**
1. Create a new repository and upload these files to it, keeping `index.html` at the top level.
2. In the repository, go to Settings → Pages → Build and deployment, choose "Deploy from a branch", then pick `main` and `/ (root)`.
3. The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

**Cloudflare Pages** works too: create a Pages project and upload the folder directly.

All three are free for a site like this, and all let you add your own domain later.

> The site must be served over https:// for the install and offline features to work. All of the hosts above do this automatically.

## Install it on a phone

- **iPhone (Safari):** open the site, tap Share, then tap "Add to Home Screen".
- **Android (Chrome):** open the site, open the ⋮ menu, then tap "Install app" or "Add to Home screen".

It opens full-screen with its own icon and works with no signal.

## Where the data lives

On the hosted site, each person's journal is saved **on their own device, in that browser**. Nothing is sent to a server, and journals don't sync between devices.

- Use **Export backup** every so often. **Import backup** restores a backup or moves a journal to another device. Importing merges entries and keeps the newer copy of each.
- On iPhone, installing the app to the Home Screen keeps its data more reliably than using it in a Safari tab.

Syncing across devices would need accounts and a small backend, such as Supabase or Firebase. That's the natural next step.

## Updating the app

1. Edit `index.html`.
2. In `sw.js`, change `VERSION` (for example `cheese-v1` → `cheese-v2`) so installed copies pick up the change.
3. Upload the folder again.

## Toward the app stores

The site is already an installable web app (a PWA). When you want App Store or Google Play listings:

- **PWABuilder** (https://www.pwabuilder.com): enter your live URL, and it packages the site for Google Play, the Microsoft Store and iOS.
- **Capacitor** (https://capacitorjs.com): wraps the same `index.html` in a native iOS or Android project. Use it if you want native features such as the camera for label photos or native sharing.

Both stores require a paid developer account. Apple also expects an app to do more than a website does, so features like photos, sync or offline use help with review.
