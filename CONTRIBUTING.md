<p align="center">
  <img src="assets/header-contributing.svg" alt="Contributing" width="100%">
</p>

<p align="center">
  Thanks for helping make X Liquid Glass better.
</p>

---

<h2 align="center">
  <img src="assets/title-ways.svg" alt="Ways to contribute" width="100%">
</h2>

<p align="center">
  <img src="assets/changes-ways.svg" alt="Ways to contribute: report a bug, suggest an idea, send a pull request, improve the docs" width="100%">
</p>

Before you start, search the existing issues to see if someone already reported or suggested the same thing.

---

<h2 align="center">
  <img src="assets/title-bug.svg" alt="Reporting a bug" width="100%">
</h2>

A good bug report makes the fix much faster. Please include:

- The theme file and version, for example `X Liquid Glass 1.8`.
- Your Fluxer base theme (Coal, Dark or Light).
- Your browser and its version.
- The steps to reproduce it, and a screenshot or a short video.
- The `data-flx` value of the element that looks wrong. Press **F12**, pick the element and copy its `data-flx` attribute.

---

<h2 align="center">
  <img src="assets/title-dev.svg" alt="Development setup" width="100%">
</h2>

1. Fork the repository and clone your fork.
2. In Fluxer, open **Settings → Themes** and import the theme file. You can also edit it beside the app to see changes live.
3. Make your change, then reload Fluxer with **Ctrl + Shift + R**.
4. Test on the **Coal**, **Dark** and **Light** base themes.

---

<h2 align="center">
  <img src="assets/title-style.svg" alt="Style guide" width="100%">
</h2>

- Target Fluxer's stable `data-flx` attributes and its CSS variables. Class names are hashed and change between builds.
- Put glass only on visible surfaces. Never on a full-screen layer, such as the modal layer: it blurs the whole screen and leaves glass behind after a pop-up closes.
- Keep `backdrop-filter` to pop-ups. Do not use it on buttons or long lists, to stay light on performance.
- Build colors with `color-mix` and the theme's variables, so other base themes keep working.
- Avoid broad selectors such as `[class*="..."]` on containers.
- Keep theme files free of notes and comments. The only comment is the header at the top, with the name, author, repository link and a short description.
- Only contribute artwork you have the right to share.

---

<h2 align="center">
  <img src="assets/title-pr.svg" alt="Pull requests" width="100%">
</h2>

Before you open a pull request, check that:

- [ ] It does one thing, and the description says what and why.
- [ ] You added before and after screenshots.
- [ ] You tested on the Coal, Dark and Light base themes.
- [ ] No glass or blur is left behind after closing pop-ups, profiles or settings.
- [ ] You updated the version in the file name and header if the behavior changed.
- [ ] X Lipack still matches the two themes it bundles.

Be kind and respectful to everyone in issues and pull requests.

---

<p align="center">
  <img src="assets/footer.svg" alt="Theme created with a heart by xMqR" width="100%">
</p>
