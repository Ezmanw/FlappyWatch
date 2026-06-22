# Flappy Bird for Wear OS

> AI‑assisted fork of the open‑source [Flappy Bird 64‑bit](https://github.com/FlappyRecreator/Flappy-Bird-64-bit) Android recreation, re‑targeted for **Wear OS smartwatches** (~400x400 round and square screens).

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd685be8-0166-4b06-a90b-afc2388b7258" alt="Flappy Bird Screenshot" width="295">
</p>

---

## 🤖 Honest disclosure

This repository is a **fork** of an existing open‑source Flappy Bird recreation. The changes that adapt it to Wear OS — rotary‑crown input, round‑screen safe insets, watch‑friendly settings, the build wiring and the GitHub Actions release pipeline — were **written with the help of an AI coding assistant**. The original gameplay code, art and audio belong to the upstream project; the watch port and modifications were authored with AI assistance and reviewed/curated by a human.

Nothing in the binary phones home, scrapes you, or behaves differently because of how it was written. The whole source tree is here for inspection.

---

## ⌚ Designed for smartwatches

This build is purpose‑built for Wear OS watches. Specifically:

- **`uses-feature android:hardware.type.watch`** — marks the APK as a Wear OS app so it surfaces properly in the watch launcher.
- **`com.google.android.wearable.standalone = true`** — runs without a paired phone.
- **Rotary input → flap.** Every tick of the rotating bezel / digital crown makes the bird jump. High‑resolution crowns (e.g. **Pixel Watch / Pixel Watch 4**) emit small continuous deltas instead of detents, so the game accumulates the deltas and synthesises "fake ticks" so a small turn = a single flap, not dozens. Spamming the crown is also rate‑limited so the bird can't be teleported.
- **Hardware buttons.** `STEM_1/2/3`, `STEM_PRIMARY`, `DPAD_CENTER`, `ENTER` and `SPACE` all flap as well, so even watches with no crown work.
- **Round‑screen aware UI.** Title, play/score buttons, the settings icon, score counter and the game‑over panel are inset inside the circle's inscribed square, scaled down, and the bottom copyright strip (which doesn't fit on a round face) is hidden. The "aspect ratio" warning is suppressed on watches.
- **Settings menu re‑tuned for the wrist.** The existing scroll view gains:
  - Rotary‑encoder scrolling with a haptic tick on every event.
  - A safe‑area top/bottom padding so the first and last rows are reachable on a round screen.
  - Larger minimum touch targets for switches, buttons and number fields.
  - The phone‑only "Live Preview" card is hidden to save vertical space.
- **Standalone, no phone required.** No internet, no companion app, no Play Services dependency.

---

## 📲 Installation (sideload)

This is distributed as a **GitHub Release APK** rather than via the Play Store — it's a fan project, the watch APK is unlisted, and sideloading is the appropriate way to ship it. See the [Releases](../../releases) page for prebuilt artifacts.

To install on a Wear OS watch:

1. Enable **ADB debugging** on the watch:
   _Settings → Developer options → ADB debugging_, then either:
   - **Debug over Wi‑Fi** (recommended on modern watches with no USB), or
   - Use the charging dock + a vendor ADB cable.
2. Pair / connect ADB:
   ```bash
   adb connect <watch-ip>:<port>
   adb pair    <watch-ip>:<pair-port>   # if prompted
   ```
3. Install the APK:
   ```bash
   adb -s <watch-serial> install FlappyBird-WearOS-release.apk
   ```
4. Launch it from the watch's app list.

> If you also have a phone with a paired watch you can use the "Install on watch" option in the standard Wear OS developer flow.

---

## 🛠 Building from source

Requires Android SDK 35 and JDK 17.

```bash
./gradlew :app:assembleDebug      # debug APK
./gradlew :app:assembleRelease    # release APK (signed with the debug key for sideloading)
```

The CI workflow in `.github/workflows/build-wear-apk.yml` produces both APKs on every push and **publishes them to a GitHub Release** whenever a tag `v*` is pushed.

---

## 🎮 Controls (cheat sheet)

| Action | Watch input |
|---|---|
| Flap | Rotary crown tick · bezel detent · `STEM_*` button · `DPAD_CENTER` · `ENTER` · `SPACE` · tap screen |
| Start round | Crown tick / tap |
| Restart after death | Crown tick / tap on the Play button |
| Open settings | Tap gear icon (top‑right) |
| Scroll settings | Rotary crown / bezel · finger drag |

---

## ❗ Legal disclaimer

This project is a **fan‑made** recreation and is **not affiliated with**, **endorsed by**, or **connected to** the original creator of *Flappy Bird*, **Dong Nguyen**, or his studio, **.GEARS**.

All original assets — including the name *Flappy Bird*, character design, and sound effects — are the property of their respective owners. This recreation is:

- Provided **free of charge**.
- **Not intended for commercial use**.
- **Does not** generate any revenue.

It has been developed with great respect for the original work and its creator. The primary goal is to **preserve and celebrate** this classic title by making it playable on modern hardware — and now, smartwatches.

If you are a copyright holder and feel that this project infringes upon your rights, please reach out and the relevant content will be taken down.

---

## 🙏 Credits & acknowledgements

- **Dong Nguyen (.GEARS)** – for creating the original Flappy Bird and inspiring this project.
- The upstream **Flappy Bird 64‑bit recreation** authors — all gameplay/physics/art code originated there.
- **Cursor / AI coding assistant** — used to author the Wear OS port (rotary input, round‑screen layout, settings re‑tuning, CI release pipeline).
- **Android Studio, Sketchware Pro, Google** – for providing the tools, libraries, and documentation that made this possible.
