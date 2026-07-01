## 2024-05-18 - Focus indicators on composite search inputs
**Learning:** Composite UI elements like search bars consisting of a container div and an inner input need visual focus cues at the container level for a unified feel. Also, decorative icons inside inputs need aria-hidden and the actual input needs an aria-label.
**Action:** Always use Tailwind focus-within utility on the parent wrapper to highlight the entire search box when the inner input is focused. Added aria-label to inputs and aria-hidden="true" to icons.
