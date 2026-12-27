# SmartCatHealth Web Console Demo (`v2.4.8`)

Interactive, standalone static preview of the **SmartCatHealth** ESP32-S3 smart cat litter box Web console.

- **100% browser-side mock API**: No hardware required; click **模拟猫咪如厕** in the top bar to watch a live visit, LED ramp, dual-photo 4:3 SVG capture, fan boost, health score update, and CSV record update.
- **Sanitized data**: Uses generic breeds (`布偶猫` / `金渐层`) and vector SVG dual-photo illustrations (zero real camera photos, LAN IPs, or push keys).
- **UI highlights (`v2.4.8` · `de-ai-ui` refined)**:
  - **Dynamic Cat Health Index cards**: One card per active cat synced live with `猫咪档案` (name, count, weight vs. baseline, pee/poop breakdown, alert scoring); disabled cats take zero space; click any card to jump to filtered records.
  - **Hover-expand / pin-lock left sidebar** with cute cat avatar & Apple SF Symbols iconography.
  - **Dual-axis telemetry trend chart** (`实时` / `5分钟` / `1小时` / `1天` / `1周`) with hover crosshair.
  - **Clickable records & dual-photo lightbox**: Click any record row with photos to open the 4:3 lightbox and switch between `入盆全身照` / `离盆砂面照` via buttons or arrow keys; sortable, filterable, paginated (`10 / 20 / 50 条/页`) with distinct semantic badges (`大便` brown / `小便` yellow / `未排泄` gray / `铲屎` green / `添砂` indigo).
  - **Zero native `prompt()` dialogs**: Inline expansion for Wi-Fi password, weight calibration, and photo deletion reasons, plus a sticky unsaved-changes bar (`#dirtyBar`) and unified shimmer skeletons.
  - **Apple iPhone / iPadOS style Settings menu** (master-detail split view on desktop, drill-down on mobile, iOS green pill toggles, readable dropdowns, unified hover highlights).
