## 2024-05-24 - Semantic HTML and Keyboard Accessibility for Navigation
**Learning:** Found that core navigation elements (logo and navigation links) were implemented as clickable `div` and `span` elements without keyboard focus support or proper ARIA roles, making the app hard to navigate for keyboard and screen reader users.
**Action:** Replaced `span`/`div` with `<button>` for action elements, wrapped nav items in a `<nav>` landmark, added `aria-current="page"` to the active item, and ensured `focus-visible` Tailwind classes are present for keyboard focus states.
