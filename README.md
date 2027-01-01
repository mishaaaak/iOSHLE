# IosHLE

![Status](https://img.shields.io/badge/status-active%20development-orange)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)
![Target](https://img.shields.io/badge/target-iOS%201%E2%80%933%20(32--bit)-lightgrey)
![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=c%2B%2B&logoColor=white)
![License](https://img.shields.io/badge/code-not%20published%20yet-red)

> **Work in Progress:** Source code and public builds are not released yet. This repository currently serves as a development tracker and roadmap.

Experimental **High-Level Emulation (HLE)** runner for classic 32-bit **iOS 1–3** games (`.ipa`) on Windows, written in C++.

Instead of emulating the entire iOS operating system, **IosHLE** intercepts Objective-C, C, UIKit, OpenGL ES, and audio calls and maps them directly to native Windows APIs.

---

## 🎮 Compatibility Matrix

| Game | Status | Video / Render | Audio | Input / Controls | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Doodle Jump** | ✅ Playable | OK | OK | OK (mouse + accel) | UI buttons, shooting, animations, and scores work |
| **Flight Control** | ✅ Playable | OK | OK | OK (swipes / taps) | `PLAY!` button, menu, and gameplay work |
| **Cut the Rope** | 🔄 In Progress | ⏳ Blue screen | — | — | Needs proper `NSRunLoop` / `CADisplayLink` loop driver instead of `everyMinute` |
| **Other 2D & 3D Games** | 📋 Planned | — | — | — | Expanding API coverage after core scheduler refactor |

---

## 🧩 Subsystems Status

| Subsystem | Status | Details |
| :--- | :---: | :--- |
| **Objective-C Runtime** | 🟢 Working | `_objc_msgSend`, guest/host class hierarchy, `UIView` fallbacks |
| **OpenGL ES 1.1 & UIKit Compositor** | 🟢 Working | 2D rendering, `glRotatef`, CgBI-PNG decoding, UI layer compositing |
| **Audio (OpenAL / AudioToolbox)** | 🟢 Working | Sound effects and basic playback |
| **Input Emulation** | 🟡 Partial | Clicks, swipes, keyboard-to-accelerometer; improving rotation & multitouch |
| **Run Loop & Timers** | 🟡 Partial | Needs full `NSRunLoop` + `NSTimer` + `CADisplayLink` queue |
| **OpenGL ES 2.0 / 3D Rendering** | 📋 Planned | Shaders, depth buffers, FBOs, and matrix math for 3D games |
| **UIKit Animations** | 📋 Planned | `beginAnimations:context:` / `commitAnimations` interpolation |
| **Launcher UI** | 📋 Planned | Simple `.ipa` file picker and game library window |

---

## 🗺️ Roadmap

### Phase 1 — Core Stability & Universality (Current)
- [ ] Replace single `loop driver` guessing with a proper `NSRunLoop` / `NSTimer` / `CADisplayLink` scheduler
- [ ] Fix **Cut the Rope** startup and frame presentation
- [ ] Universal touch delivery (`touchesBegan` / `touchesMoved` / `touchesEnded` / `touchesCancelled`) with automatic orientation handling
- [ ] Deduplicated `[MISSING]` logger for unimplemented selectors and C functions
- [ ] Automated headless smoke tests across multiple `.ipa` files

### Phase 2 — Expanded Support & 3D Games
- [ ] Full **OpenGL ES 1.1** edge cases and **OpenGL ES 2.0** support for classic 3D iOS games
- [ ] Better **VFP / float math** and physics compatibility (e.g., Box2D-based games like *Angry Birds*)
- [ ] Expanded **UIKit** coverage, including `UIView` animations and `UIImageView` sprite animations
- [ ] Enhanced audio support (`AVAudioPlayer`, `AudioUnit`, background music streaming)
- [ ] Broader compatibility across **iOS 1.0 – 3.x** (and potentially early iOS 4 titles)

### Phase 3 — Usability & First Release
- [ ] Built-in graphical launcher (`.ipa` browser, per-game settings, resolution scaling)
- [ ] Clean repository structure & `.gitignore`
- [ ] First public **Alpha** release (source code + Windows binary)

---

## ⚠️ Disclaimer

This repository contains documentation and progress tracking only. No copyrighted game files (`.ipa`), BIOS dumps, or Apple proprietary assets will ever be hosted here.
