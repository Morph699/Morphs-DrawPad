<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/5d756e83-b522-42dd-9cc1-818374c9097e" />

### Morphs DrawPad — Mobile-First Image Callout & Annotator

**Tagline:** *Point it out, circle it, highlight it, or hide it — straight from your phone or browser with zero clutter and full thumb-reach ergonomics.*

---

### Overview
**Morphs DrawPad** is a 100% free, zero-dependency HTML5 markup utility crafted specifically to eliminate the friction of pointing things out on screenshots and photos. Built without external frameworks, CDNs, or tracking scripts, it turns any device into a precision markup desk where you can open an image, drop arrows, circles, pins, spotlights, or redactions, and export or share the result at **100% full original image resolution**.

---

### Ergonomics & Layout Architecture

* **Single-Row Top Action Deck:**
  * Clean, non-wrapping primary toolbar: **`Open`**, **`Blank`**, **`Paste`**, **`Undo`**, **`Redo`**, **`Clear`**, and **`Save`** all live on a single horizontal row designed to fit phone screens without dropping buttons onto a second line.
  * Dedicated **Brush & Palette Bar** with 7 high-visibility presets, custom color picker, stroke **Size** slider, **Alpha/Dim** slider, and a 1-tap **Pin #1** counter reset.
  * **Collapsible Top Deck (`▲ Hide Bar` / `▼ Show Bar`):** Tuck the entire header upward with one tap to give your image maximum vertical screen real estate.

* **Vertical Left Tool Rail (`◀` / `▶`):**
  * Stacks all primary drawing and callout tools down the left edge of the screen: **`Arrow`**, **`Line`**, **`Circle`**, **`Box`**, **`Pen`**, **`Mark`**, **`Spot`**, **`Redact`**, **`Pin #`**, and **`Text`**.
  * Features a quick edge-tab to collapse the entire rail to the left, expanding the canvas to the screen border.

* **Bottom-Right Stack (`Move` over `Pan`):**
  * **`Move`:** Placed directly above `Pan` under your thumb. Tap `Move` to select any existing shape, stroke, text, or pin on the canvas—a high-visibility cyan dashed outline with anchor handles appears, letting you grab and slide the annotation anywhere on the screen with full Undo/Redo integration.
  * **`Pan`:** Positioned at the bottom-right corner for one-handed canvas navigation when zoomed in.

* **Bottom-Left Floating Zoom Deck (`Zooooom`):**
  * Compact floating pill with **`-`**, **`Fit`**, and **`+`** docked neatly in the lower-left corner, ensuring canvas zoom and reset controls never crowd the top bars.

---

### Smart Interaction & Workflow Upgrades

* **Tap-to-Turn-ON / Tap-to-Turn-OFF (Safe Idle Mode):**
  * Every tool button (including `Move` and `Pan`) acts as an active toggle. Tapping your selected tool a second time puts the app into **Idle** mode, preventing accidental pen marks, stray circles, or unwanted pins when simply resting your finger or scrolling.
* **Hardened Text Callout Workflow:**
  * Placing a text label triggers on a clean finger lift (tap distance < 10px) with an integrated **350ms backdrop guard**, eliminating the common mobile bug where lifting your finger instantly dismisses the popup.
  * Supports native mobile keyboard **Enter / Done** key interception to instantly commit the callout, drop the soft-keyboard, and refresh the canvas.
* **Pro-Grade Callout Tools:**
  * **Arrow & Line:** Crisp directional pointers and connectors.
  * **Circle & Box:** Frame buttons, dialogs, or errors with high-contrast outlines.
  * **Spotlight (Focus Mask):** Dims the surrounding image while punching out full-brightness focus zones.
  * **Pixelate / Blur Redact:** Obscures account numbers, emails, passwords, or personal details before sharing.
  * **Auto-Incrementing Pins (`1`, `2`, `3`…):** Drops numbered step indicators with dynamic WCAG text contrast inside the badge.

---

### Platform, Privacy & Runtime Safety

* **26px Notch Safe-Zone Buffer:**
  * A dedicated 26px hazard-striped buffer toggleable in settings to push content cleanly below Android camera cutouts and mobile browser URL bars.
* **11 Contrast-Safe Themes + Real-Time Mixer (#11):**
  * All 10 ecosystem themes (Slate, Stealth, Matrix, Yellow, Pink, Dracula, Blood, Nordic, Solarized, Amber) plus the **#11 Theme Mixer** are unlocked for free.
  * Built-in relative luminance calculations guard against black-on-black or white-on-white text across all buttons, inputs, and active tool states.
* **Zero Plaintext Email & Support Relay:**
  * Zero personal email addresses exist in the source code or DOM. Direct support is routed strictly through the official Morphs Creations Payhip contact relay.
* **Universal Downloader Bridge:**
  * Automatically routes exports through the **Native Web Share API** on mobile devices, the **TempFile.org HTTPS bridge** in Android WebViews/containers, or direct **Blob Anchor** downloads in desktop browsers.
* **Pure-RAM Master Factory Reset:**
  * Completely purges canvas memory, undo stacks, image cache, and saved local settings without triggering page reloads (`window.location.reload()` is banned), keeping hybrid app wrappers completely stable.
