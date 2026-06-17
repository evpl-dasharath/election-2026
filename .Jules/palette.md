## 2024-06-17 - Keyboard Accessible Navigation
**Learning:** Found non-semantic elements (`span` and `div`) used for main navigation items and the logo, making them unreachable via keyboard tab navigation.
**Action:** Always use semantic `<button>` or `<a>` tags for navigation, include `aria-current` for active states, and ensure visible focus states using `focus-visible:` utilities.
