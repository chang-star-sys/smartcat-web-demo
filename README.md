# SmartCatHealth Web Console Demo (`v2.5.1`)

Interactive, standalone static preview of the **SmartCatHealth** ESP32-S3 smart cat litter box Web console.

- **100% browser-side mock API**: No hardware required; click **模拟猫咪如厕** in the top bar to watch a live visit, LED ramp, dual-photo 4:3 SVG capture, fan boost, health score update, and CSV record update.
- **Sanitized data**: Uses generic breeds (`布偶猫` / `金渐层`) and vector SVG dual-photo illustrations (zero real camera photos, LAN IPs, or push keys).
- **UI highlights (`v2.5.1` · `de-ai-ui` refined)**:
  - **SD-synced single source of truth (Policy A)**: Today's count equals `小便 + 大便` (excludes patrol visits), with one-click `校对统计` reconciling directly from records.
  - **Dynamic Cat Health Index cards**: One card per active cat synced live with `猫咪档案` (name, count, weight vs. baseline, pee/poop breakdown, alert scoring); disabled cats take zero space; click any card to jump to filtered records.
  - **Apple-style auto-save & `0 = Off` settings**: Zero save button on Settings (debounced autosave for toggles/selects, blur/Enter validation for numbers); 5 threshold alerts use `0 = Off` without redundant toggles; unified lighting/photo brightness; conditional row folding; collapsible `高级参数` drawers; live dead-button hiding when peripherals are disabled.
  - **Router-style dedicated `工作模式` page**: Visually separated Node 1 / 2 / 3 hardware role switcher with warning banner and confirmation prompt.
  - **Gesture & keyboard navigation everywhere**: Lightbox `‹`/`›` arrows, `←`/`→` keys, swipe left/right, swipe down to close (per-record dual-photo loop + full gallery browsing), table keyboard pagination, iOS Settings swipe-back, and touch crosshair on the trend chart.
  - **Hover-expand / pin-lock left sidebar** with cute cat avatar & Apple SF Symbols iconography.
  - **Zero native `prompt()` dialogs**: Inline expansion for Wi-Fi password, weight calibration, and photo deletion reasons, plus sticky unsaved-changes bar on `猫咪档案` and unified shimmer skeletons.
