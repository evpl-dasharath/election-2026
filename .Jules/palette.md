# Palette Journal

## 2024-05-15 - [GlobalHeader Accessibility Improvements]
**Learning:** React elements with `onClick` handlers used as interactive buttons (e.g., logo, pill summaries, nav items) need proper semantic HTML (like `<button>`), `aria-label` or `aria-current`, and visible focus states (`focus-visible:ring-2`) to be fully keyboard accessible and screen-reader friendly.
**Action:** Always replace `div` or `span` tags that act like buttons with `<button>` elements, add keyboard focus outline styles using Tailwind, and provide screen-reader context using ARIA attributes.
