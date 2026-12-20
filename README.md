# Amir Games Studio

Source of https://amirgamesstudio.github.io/, the home page of Amir Games Studio: casual mobile games for Android, made by one developer.

It is a single static page (`index.html`), with no build step and no dependencies.

## What is on the page

- **Available now:** Alien Escape, with a Google Play link.
- **Coming soon:** Ring Run, Baby Chaos 1, Rope Walker, Spinten, Qalamkar.
- **Contact:** email and GitHub.
- Footer: link to the privacy policy.

## Files

```
index.html     the whole site (HTML + CSS)
app-ads.txt    AdMob seller declaration (must stay at the site root)
icons/         optional local fallback icons
```

## Icons

Icons are loaded from the content repo:

`https://raw.githubusercontent.com/AmirGamesStudio/amir-games-content/main/shared/icons/<name>.png`

If that fails, the page tries `icons/<name>.png` in this repo, and if that fails too, it shows a letter tile (for example `AE`). So a missing icon never shows a broken image.

To change an icon, replace the file in `amir-games-content/shared/icons/` (see that repo's README). No change is needed here.

## Common edits

**Publish a game:** move its card from "Coming soon" to "Available now", add `live` to the card class, change the badge to `On Google Play` and replace the disabled button with:

```html
<a class="btn" href="https://play.google.com/store/apps/details?id=PACKAGE">Get it on Google Play</a>
```

**Add a game:** copy an existing card, set the name, description and icon file name (`shared/icons/<name>.png`), and pick an icon colour class (`a` to `f`, defined in the CSS).

**Change contact links:** edit the `Contact` section near the bottom of `index.html`.

## Deploy

GitHub Pages serves the `main` branch of the repo `AmirGamesStudio.github.io`. Commit and push, and the site updates in about a minute.

Preview locally by opening `index.html` in a browser.

## Related

- Content for the games: https://github.com/AmirGamesStudio/amir-games-content
- Privacy policy: https://amirgamesstudio.github.io/amir-games-privacy/

## Contact

- Email: parisashafiee859@gmail.com
- GitHub: https://github.com/AmirGamesStudio/
