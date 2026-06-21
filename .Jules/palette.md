## 2026-06-21 - Semantic HTML for Navigation
**Learning:** The codebase previously used non-interactive elements (`<div>`, `<span>`) with `onClick` handlers for navigation, which hurts accessibility (missing keyboard focus, incorrect screen reader roles).
**Action:** Replaced these elements with native `<button>` tags, added `aria-label` for the logo, `aria-current="page"` for active items, and Tailwind `focus-visible` classes to ensure proper accessibility and keyboard navigation.
