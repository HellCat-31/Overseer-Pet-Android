# Overseer Pet for Android ΦωΦ

![Platform](https://shields.io/badge/Android-252A34?logo=android&logoColor=9D8EC7)
![Language](https://shields.io/badge/Java-252A34?logo=openjdk&logoColor=9D8EC7)
![Network](https://shields.io/badge/Offline-252A34?logo=statuspage&logoColor=9D8EC7)
![Version](https://shields.io/github/v/release/HellCat-31/Overseer-Pet-Android?label=Ver&labelColor=252A34&color=9D8EC7)

A lightweight, procedural **Rain World Overseer** desktop pet that lives on top of your Android screen, crawls along your app windows and keyboard, exchanges glyphs with its flock, and projects custom holograms.

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/551bc1d2-17a7-4a74-980d-efae883e17e8" width="480" alt="Overseer climbing a media player window, projecting a hologram, and dispersing" />
</p>

<table>
  <tr>
    <td width="180" valign="top">
      <img src="https://github.com/user-attachments/assets/18d406ef-9f98-4dd6-bd31-a4c4a1fe9ab6" width="160" alt="Two Overseers exchanging glyphs along a keyboard edge" />
    </td>
    <td valign="middle">
      <strong>Glyph Contact &amp; Anchor Context</strong><br />
      Seamless loop on a keyboard edge: two Overseers align, trade glyphs, and hold a brief link before resetting.
    </td>
  </tr>
</table>

---

### 📥 Download

(🌒ω🌘) **[Download Latest Release (APK)](https://github.com/HellCat-31/Overseer-Pet-Android/releases/latest)**

*(Note: Since this app is distributed outside Google Play, Play Protect may ask you to confirm installation the first time—tap **"Install anyway"**).*

---

### ✨ Features

* **Multi-Spawn, Unit Scale & AI Directives:** Spawn a flock of **1 to 4 unique Overseers** with randomized palettes, stem lengths, and tentacle counts. Adjust their **Unit Scale (50%–160%)**, switch behavior directives (*Explorer, Neutral, Skittish*), and watch them link up to exchange ancient glyphs or project pentagonal blade pointers. *(Psst... there is also a hidden overdrive mode tucked inside the swarm dial 👁️)*
* **Reactive Core Explosions:** Tap an Overseer to detonate its core—the shockwave startles nearby units before the curious swarm gathers around to inspect the bouncing debris.
* **Living Iterator Control Deck:** Features an articulated 3-petal projector probe that wanders along the bay perimeter—or tucks away to reveal the living red memory conflux inside if you tap to distract it.
* **Interactive OLED Touch Pad:** Linked to the inductive mode rail on the right, switching between three workspaces:
  * **Standby:** Live diagnostics for Overlay & Accessibility permissions.
  * **Palette Studio:** Classic Iterator color presets (*LTTM, FP, SRS, NSH, SOS, UI, CW*) with an active rotation pool.
  * **Optic Calibrator:** Real-time *Monochrome, Contrast, Bloom,* and *Scan Noise* filters—long-press to "bake" custom images into your hologram buffer with CRT scanlines.
* **Smart Screen Navigation:** Detects floating windows, split-screens, and your keyboard completely offline, zipping across empty gaps as high-speed sparks.
* **100% Offline & Ultra-Lightweight (~2.3 MB):** Written in pure native Java (`Canvas` + `WindowManager` + `AccessibilityService`) with **zero Internet permissions** in the manifest, optimized procedural math, and a **`HQ / LITE` glow toggle** to save battery or keep your flock running smoothly while gaming.


---

<details>
<summary><b>🧭 Quick Controls / Cheat Sheet (Tap to expand)</b></summary>
<br>

**1. Optic Calibrator & Gestures** *(Tap screen, swipe filters & hold to save)*
<img src="https://github.com/user-attachments/assets/e5ff5268-e7df-4f4f-bf8c-7482fc50fc1e" width="320" />

**2. Swarm Dial & Mode Rail** *(Switch workspace modes & flock size)*
<img src="https://github.com/user-attachments/assets/cab18169-dfa8-467b-a28d-411959deee19" width="320" />

**3. Auxiliary Sub-Panel** *(Hologram quota, debug grid & AI directives)*
<img src="https://github.com/user-attachments/assets/28a626e9-3490-4b4b-9796-dc4557964b00" width="320" />

</details>

---

### ⚙️ Setup Guide (Android 13+)

Because this is a sideloaded APK, modern Android versions restrict Accessibility permissions by default:

1. Install the APK.
2. Open your phone's **Settings → Apps → Overseer Pet (App Info)**.
3. Scroll down to **Advanced settings** and enable **"Allow restricted settings"** *(on some devices, tap the top-right `⋮` menu first)*.
4. Open the app and grant **Display over other apps** and **Accessibility Service** on the Standby screen until the status turns green.
   > *Tip for MIUI / HyperOS users: If the service shows `WARNING // RE-TOGGLE` after updating an APK over an older version, simply toggle the Accessibility service Off and back On.*

---

### 🗺️ Roadmap to v1.0

- [x] **Interactive Control Deck:** Letting Overseers perch on and scan buttons and rail sparks inside the app's own UI.
- [ ] **Music Reactivity:** Reactive behaviors and album-art hologram syncing while listening to music.
- [ ] **Material You & Haptics:** Wallpaper accent color matching and tactile vibration feedback for switches and dials.
- [ ] **Custom Palette Editor:** Create and save custom Overseer color schemes alongside Iterator presets.

### ⚖️ Disclaimer & Credits

* **Fan-Made Project:** *Overseer Pet for Android* is an unofficial, non-commercial fan project created out of love for *Rain World*. It is completely free, contains no ads or monetization, and is not affiliated with, endorsed, or sponsored by **Videocult** or **Akupara Games**.
* **Intellectual Property:** *Rain World*, Overseers, Iterators, and all related concepts and lore are the intellectual property of **Videocult** and **Akupara Games**.
* **User Content & Privacy:** Custom images loaded from your device are processed locally for personal hologram projection and are never uploaded anywhere. Users are responsible for the content they choose to display.
* **Distribution:** This software is provided *"as is"*, without warranty of any kind. The compiled APK is free for personal use; source code is currently closed (*All Rights Reserved*).
* **[It's harmless](https://www.virustotal.com/gui/file/2bd15a2aa5767b50ecfb00d9d4bd8114daad8431d87246564c8e3db3fa9db141/details)**
