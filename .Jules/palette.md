## 2026-06-15 - [Search Input Accessibility and Focus]
**Learning:** When building composite UI elements like search bars where a container wraps an input and icon, adding 'focus-within:' utility classes to the parent container is the most effective way to indicate keyboard focus.
**Action:** Always ensure inputs have explicit 'aria-label's and mark decorative icons with 'aria-hidden="true"'. Use 'focus-within:ring-2' on the container to show focus.
