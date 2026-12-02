# Notes for AI agents working on Slip Desk

Read this before changing anything in this repository.

## Always bump the footer version

Every time you change the app (any edit to `slip-desk.html`, `css/`, `js/` or `pages/`), update the version shown in the footer **as part of the same change**, without being asked.

1. In `js/app.js`, change the `version:` line (currently `'v1.157'`), found in the footer config object near the top of the footer section. The footer shows it as "Slip Desk · IT support tool · vX.Y".
2. Use the `vMAJOR.MINOR` format:
   - **MINOR is a single digit, 0 to 9.** It goes up by one for every piece of work that changes how the app looks or behaves (v2.3 -> v2.4).
   - **After .9 the next version is the next whole number** (v2.9 -> v3.0). This happens on its own, without being asked. Never write a two-digit minor such as v2.10.
   - **The next change after v1.157 is v2.0.** The old three-digit numbers (v1.94, v1.157 and so on) are retired.
   - The `?v=` cache numbers in `slip-desk.html` are a separate counter and are not affected: they keep going up by one per edited file.
   - Do not bump it for changes to documentation or the scratch file only.
3. If you edited a script that `slip-desk.html` loads with a `?v=` number (for example `js/app.js?v=14`), raise that number by one too, so browsers do not keep serving the old cached file.
4. Tell the owner the new version number in your reply, with a one-line summary of what changed.

## Always give the git steps

At the end of every reply that changes the app, give the owner the git commands to ship it, from `git add .` down to `git push`, ready to copy and paste, with the new version number in the commit message. Example:

```
git add .
git commit -m "v2.4: one-line summary of the change"
git push
```

Only give the commands; do not run them unless the owner asks.

## Other conventions

- The app is plain HTML, CSS and JS and must keep working by double-clicking `slip-desk.html` (no build step, no server).
- Pages are `.js` files in `pages/`, not `.html`, on purpose (see `README.md`).
- `nav-notch-scratch.html` is a test page for the navbar and footer. Try layout ideas there first when the owner asks, and only copy them into the real project once approved.
- The footer styles live inside `js/app.js`, not in `css/`. Navbar styles are in `css/01-base.css`.
