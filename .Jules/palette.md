## 2024-07-05 - Navigational Items Semantic Structure
**Learning:** In React Single Page Apps, navigation tabs are often built with simple `<span>` or `<div>` elements with `onClick` handlers. This breaks keyboard navigation (tabbing) and screen reader identification.
**Action:** Always use `<button>` (or `<a>` with `href`) for navigational elements, add `aria-current="page"` for active states, and include `focus-visible:` styles to ensure keyboard accessibility.
