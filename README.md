<p align="center">
  <img src="assets/header.svg" alt="X Liquid Glass" width="100%">
</p>

<p align="center">
  Clear glass for Fluxer: transparent pop-ups, a soft blur, thin white edges and iOS-style emojis.
</p>

---

<h2 align="center">
  <img src="assets/title-about.svg" alt="About" width="100%">
</h2>

**X Liquid Glass** is a small collection of custom CSS themes for Fluxer. It turns the app into clear glass and can swap the emojis you see for the iOS style. It comes in three files, so you can pick what you like:

| File | What it is |
| --- | --- |
| `X Lipack 1.0.css` | The pack: the glass theme and the emoji theme in a single file. |
| `X Liquid Glass 1.8.css` | The theme: liquid glass for the whole app. |
| `X Emoji iOS 1.0.css` | The emoji theme: iOS-style emojis. |

---

<h2 align="center">
  <img src="assets/title-lipack.svg" alt="X Lipack 1.0" width="100%">
</h2>

**The pack.** X Lipack 1.0 bundles X Liquid Glass 1.8 and X Emoji iOS 1.0 into one file, so you import once and get everything. Use it on its own. Do not enable it together with the other two, because their rules would be loaded twice.

<p align="center">
  <img src="assets/changes-lipack.svg" alt="What X Lipack changes: liquid glass UI, iOS-style emojis, one import" width="100%">
</p>

> The file is about 8 MB because the emoji images are embedded in the CSS.

---

<h2 align="center">
  <img src="assets/title-glass.svg" alt="X Liquid Glass 1.8" width="100%">
</h2>

**The theme.** Pop-ups, menus, profiles, settings, tooltips, the user bar and the message action bar become clear glass: a transparent interior, a light blur that slightly distorts what sits behind it, and a hairline white edge that reads like a reflection. On the Coal base theme the app uses a soft near-black (`#050506`). On other base themes Fluxer keeps its own colors and the glass follows them.

<p align="center">
  <img src="assets/changes-glass.svg" alt="What X Liquid Glass changes: glass pop-ups, blur and refraction, hairline edges, mini cards, soft black base, smooth motion" width="100%">
</p>

**Good to know**

- Tested on Chromium-based browsers (Brave, Chrome, Edge). The background distortion relies on an SVG filter.
- The glass is only applied to visible surfaces, and the blur is kept to pop-ups to stay light on performance.

---

<h2 align="center">
  <img src="assets/title-emoji.svg" alt="X Emoji iOS 1.0" width="100%">
</h2>

**The emoji theme.** Replaces the emojis you see with the iOS style in messages, reactions and the emoji picker. It only changes what you see. Everyone else keeps seeing the regular emojis.

<p align="center">
  <img src="assets/changes-emoji.svg" alt="What X Emoji iOS changes: messages, reactions, emoji picker, only for you" width="100%">
</p>

**Good to know**

- It covers 3,629 of the 3,979 emojis Fluxer uses. Newer emojis fall back to the regular style.
- In the picker, the grid is swapped for the default skin tone only.
- The file is about 8 MB because the images are embedded in the CSS.
- For personal use. The emoji artwork belongs to its respective owners.

---

<h2 align="center">
  <img src="assets/title-install.svg" alt="Installation" width="100%">
</h2>

1. Download the `.css` file you want from this repository.
2. In Fluxer, open **Settings → Themes**.
3. Under **Your themes**, click **Import CSS** and choose the file.
4. Turn the theme on. For the full black look, pick the **Coal** base theme.

Use either **X Lipack 1.0** on its own, or **X Liquid Glass 1.8** and **X Emoji iOS 1.0** separately. Not both at once.

---

<h2 align="center">
  <img src="assets/title-contributing.svg" alt="Contributing" width="100%">
</h2>

Ideas, bug reports and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to see how to help.

---

<p align="center">
  <img src="assets/footer.svg" alt="Theme created with a heart by xMqR" width="100%">
</p>
