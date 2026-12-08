# The-extension-that-doesn-t-work

**Status: empty.** The name is the whole current state: there's no extension here yet, only this
README.

If you want to turn this into the one that does work, start with the smallest loadable extension
and grow from there:

1. `manifest.json` with `manifest_version: 3`, a name, a version, and an action popup.
2. `popup.html` with a single button.
3. `popup.js` that does one visible thing — read the current tab's title, count something on the
   page, change a color.
4. Load it via `chrome://extensions` → Developer mode → **Load unpacked**.

Once it loads and that button works, it's already ahead of the name.
