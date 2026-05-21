## 2024-05-21 - [GlobalHeader Accessibility]
**Learning:** Found a pattern of using `<div>` and `<span>` with `onClick` handlers for interactive elements (like logos functioning as home links and top navigation links). This violates semantic HTML principles, preventing keyboard navigation and screen reader recognition.
**Action:** Always use `<button>` or `<a>` elements for interactive elements, and apply Tailwind's `focus-visible:` utilities to ensure keyboard focus states are clear.
