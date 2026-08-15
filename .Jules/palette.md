## 2024-05-18 - Missing ARIA Labels on Icon Buttons
**Learning:** Found multiple instances where close or clear "x" or "✕" icon buttons lacked `aria-label`s, rendering them inaccessible to screen readers. This seems to be a common pattern across different components (e.g., `AviationCommandBar.ts`, `AirlineIntelPanel.ts`, `ConsumerPricesPanel.ts`).
**Action:** When adding or reviewing new icon-only buttons (especially close/clear actions), always ensure `aria-label` or `label` is provided to maintain accessibility standards.
