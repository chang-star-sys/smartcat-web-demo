# SmartCatHealth Web Console Demo (`v2.4.7`)

Interactive, standalone static preview of the **SmartCatHealth** ESP32-S3 smart cat litter box Web console.

- **100% browser-side mock API**: No hardware required; click **模拟猫咪如厕** in the top bar to watch a live visit, LED ramp, dual-photo SVG capture, fan boost, and CSV record update.
- **Sanitized data**: Uses generic breeds (`布偶猫` / `金渐层`) and vector SVG dual-photo illustrations (zero real camera photos, LAN IPs, or push keys).
- **UI highlights**:
  - Hover-expand / pin-lock left sidebar with cute cat avatar & Apple SF Symbols iconography
  - Dual-axis telemetry trend chart (`实时` / `5分钟` / `1小时` / `1天` / `1周`) with hover crosshair
  - Sortable, filterable, paginated records table (`10 / 20 / 50 条/页`) with distinct semantic badges (`大便` brown / `小便` yellow / `未排泄` gray / `铲屎` green / `添砂` indigo)
  - Apple iPhone / iPadOS style Settings menu (master-detail split view on desktop, drill-down on mobile, iOS green pill toggles, unified hover highlights)
