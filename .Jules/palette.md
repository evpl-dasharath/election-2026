## 2026-05-22 - [Interactive Elements as Divs/Spans]
**Learning:** Found critical accessibility issues where primary navigation items and logos were structured as `<div>` or `<span>` elements with `onClick` handlers. This completely excludes keyboard users (no tab focus) and screen reader users (no button role).
**Action:** When creating or modifying navigational and interactive components, ensure they use semantic HTML like `<button>` or `<a>`. Include proper `focus-visible` states and `aria` attributes (like `aria-current="page"`) to convey interactive state natively.
