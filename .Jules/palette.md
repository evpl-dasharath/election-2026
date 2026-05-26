
## 2024-05-18 - Search Bar Accessibility & Focus Indicators
**Learning:** Composite UI elements like search bars (where an icon and input are wrapped in a container to look like a single input) often lack visible focus states and proper screen reader semantics. Users relying on keyboard navigation may miss the focus state if only the hidden outline is targeted, and screen readers may announce decorative icons redundantly.
**Action:** Always apply `focus-within:ring-2` (and appropriate color utilities) on the parent wrapper container to visually indicate focus. Ensure the inner input has an explicit `aria-label` describing its purpose, and hide decorative icons using `aria-hidden="true"`.
