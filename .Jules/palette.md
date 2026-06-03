## 2024-06-03 - Added keyboard focus to GlobalHeader interactive elements
**Learning:** Interactive elements implemented using `<div>` or `<span>` elements with `onClick` handlers lack native keyboard accessibility, making them unreachable via Tab navigation and lacking focus states.
**Action:** Replace `onClick` on non-interactive elements with semantic `<button>` elements, add `focus-visible:` classes for clear focus indicators, and ensure non-clickable elements don't receive focus. For elements that function as navigational links, use semantic `aria-current` indicators when active.
