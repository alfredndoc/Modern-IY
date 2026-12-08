# Modern IY

A modernized, bug-fixed, and glass-styled fork of **Infinite Yield FE (v6.5)**. It keeps every original IY command and plugin API intact while upgrading the UI, fixing long-standing stability bugs, and adopting modern Roblox APIs.

---

## Why It's Better Than Stock IY

### 1. Glass UI & Built-in Themes
* **Frosted Glass Styling:** Adds `UICorner`, rim-lit `UIStroke` gradients, `UIShadow` depth, `BuilderSans` typography (`FontFace`), and hover micro-interactions across the command bar, notifications, tooltips, and popups.
* **Instant Theme Presets:** Switch between curated palettes (`purple`, `cyan`, `emerald`, `amber`, `red`, `classic`) or toggle translucent glass mode on the fly without breaking custom color saves.

### 2. Modern Roblox APIs & Accessibility
* **Accessibility Sync:** Automatically listens to `GuiService.ReducedMotionEnabled` and `GuiService.PreferredTransparency`, adjusting animations and glass opacity in real time (plus a manual `;reducedmotion` toggle).
* **Single-Tween Engine (`uiTween`):** Cancels overlapping tweens on the same UI object so rapid dragging, minimizing, and notifications never jitter or stack.
* **Executor-Safe Fallbacks:** Uses `cloneref` for services and wraps modern APIs (`UIShadow`, `FontFace`) in `pcall` so older executors/clients never crash.

### 3. Core Bug Fixes & Performance
* **No Memory Leaks:** Rewrote `notify()` with a single-owner token and cleans up `dragGUI()` global input listeners when windows are destroyed.
* **No Lost Windows:** Clamps window dragging inside the viewport with a 40px grab margin and fixes `CamViewport()` returning `nil` when no camera is active.
* **Pattern-Safe Command Prefix:** Escapes Lua pattern characters (like `.`, `%`, `^`) when stripping the command prefix in the command bar.
* **`DisplayOrder` Fix:** Corrects `MAX_DISPLAY_ORDER` to `int32` max (`2147483647`) instead of overflowing `double` max.
* **Resilient Asset Loading & Faster Logs:** Downloads UI icons individually (so one failed download doesn't abort the rest) and optimizes chat log scrolling to `O(1)`.
* **Better Feedback & Mobile UX:** Shows notifications for unknown commands/runtime errors and enlarges the mobile `"IY"` quick-open button to a `44×44` touch target.

---

## Added Commands

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `;theme [name]` | `iytheme` | Applies a Glass theme (`purple`, `cyan`, `emerald`, `amber`, `red`, `classic`). |
| `;glass [true/false]` | `glassui` | Toggles translucent Glass UI mode and drop shadows. |
| `;reducedmotion [true/false]` | `nomotion` | Disables/enables UI animations (auto-synced with Roblox settings). |

---

## Notes
* **Compatibility:** Existing `IY_FE.iy` configs, waypoints, keybinds, event binds, and `.iy` plugins work out of the box.
* **Updates:** As a modified fork, it will not auto-pull future upstream `EdgeIY/infiniteyield` updates unless updated manually (and `;keepiy` will load the upstream script on teleport unless pointed to your hosted source).
