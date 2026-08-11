## 2024-08-11 - Add ARIA labels to icon-only buttons
**Learning:** Found multiple instances where icon-only buttons (like `x`, `+`, `-`, `文`) lacked screen-reader accessible names across panels (`AirlineIntelPanel`, `DeckGLMap`, etc.). `title` attributes alone are not sufficient for a11y.
**Action:** Always add `aria-label` to buttons without visible text.
