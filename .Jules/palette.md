## 2024-05-24 - Semantic navigation & keyboard focus accessibility
**Learning:** Using `span` or `div` elements with `onClick` handlers for navigation and interactive elements prevents them from being keyboard accessible and lacks semantic meaning for screen readers. Conditionally clickable items need to be semantic when actionable.
**Action:** Always use `<button>` or `<a>` tags for interactive items, provide `focus-visible:ring-2` styles using Tailwind for keyboard accessibility, and mark active navigation items with `aria-current="page"`.
