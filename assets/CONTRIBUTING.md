<p align="center">
  <img src="assets/header-contributing.svg" alt="Contributing" width="100%">
</p>

<p align="center">
  Thanks for helping make X Liquid Glass better.
</p>

<br>

---

<br>

<h2 align="center">
  <img src="assets/title-ways.svg" alt="Ways to contribute" width="100%">
</h2>

<br>

<p align="center">
  <img src="assets/changes-ways.svg" alt="Ways to contribute: report a bug, suggest an idea, send a pull request, improve the docs" width="100%">
</p>

<br>

<p align="center">
  Before you start, search the existing issues<br>
  to see if someone already reported or suggested the same thing.
</p>

<br>

---

<br>

<h2 align="center">
  <img src="assets/title-bug.svg" alt="Reporting a bug" width="100%">
</h2>

<br>

<p align="center">
  A good bug report makes the fix much faster. Please include:<br><br>
  The theme file and version, for example <code>X Liquid Glass 1.8</code>.<br><br>
  Your Fluxer base theme (Coal, Dark or Light).<br><br>
  Your browser and its version.<br><br>
  The steps to reproduce it, and a screenshot or a short video.<br><br>
  The <code>data-flx</code> value of the element that looks wrong.<br>
  Press <b>F12</b>, pick the element and copy its <code>data-flx</code> attribute.
</p>

<br>

---

<br>

<h2 align="center">
  <img src="assets/title-dev.svg" alt="Development setup" width="100%">
</h2>

<br>

<p align="center">
  1. Fork the repository and clone your fork.<br><br>
  2. In Fluxer, open <b>Settings → Themes</b> and import the theme file.<br>
  You can also edit it beside the app to see changes live.<br><br>
  3. Make your change, then reload Fluxer with <b>Ctrl + Shift + R</b>.<br><br>
  4. Test on the <b>Coal</b>, <b>Dark</b> and <b>Light</b> base themes.
</p>

<br>

---

<br>

<h2 align="center">
  <img src="assets/title-style.svg" alt="Style guide" width="100%">
</h2>

<br>

<p align="center">
  Target Fluxer's stable <code>data-flx</code> attributes and its CSS variables.<br>
  Class names are hashed and change between builds.<br><br>
  Put glass only on visible surfaces. Never on a full-screen layer, such as the modal layer:<br>
  it blurs the whole screen and leaves glass behind after a pop-up closes.<br><br>
  Keep <code>backdrop-filter</code> to pop-ups.<br>
  Do not use it on buttons or long lists, to stay light on performance.<br><br>
  Build colors with <code>color-mix</code> and the theme's variables,<br>
  so other base themes keep working.<br><br>
  Avoid broad selectors such as <code>[class*="..."]</code> on containers.<br><br>
  Keep theme files free of notes and comments.<br>
  The only comment is the header at the top, with the name, author, repository link and a short description.<br><br>
  Only contribute artwork you have the right to share.
</p>

<br>

---

<br>

<h2 align="center">
  <img src="assets/title-pr.svg" alt="Pull requests" width="100%">
</h2>

<br>

<p align="center">
  Before you open a pull request, check that:<br><br>
  It does one thing, and the description says what and why.<br><br>
  You added before and after screenshots.<br><br>
  You tested on the Coal, Dark and Light base themes.<br><br>
  No glass or blur is left behind after closing pop-ups, profiles or settings.<br><br>
  You updated the version in the file name and header if the behavior changed.<br><br>
  X Lipack still matches the two themes it bundles.
</p>

<br>

<p align="center">
  Be kind and respectful to everyone in issues and pull requests.
</p>

<br>

---

<br>

<p align="center">
  <img src="assets/footer.svg" alt="Theme created with a heart by xMqR" width="100%">
</p>
