## 2026-05-25 - Semantic HTML & Focus States
**Learning:** React components sometimes use interactive `onClick` handlers on `<div>` or `<span>` elements without keyboard accessibility, violating WCAG principles.
**Action:** Replace interactive non-semantic elements with `<button>` tags (or links), attach appropriate `aria-label`s, and add Tailwind's `focus-visible` utility for consistent keyboard navigation.
