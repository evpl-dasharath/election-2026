## 2025-05-27 - [Interactive Elements Semantics]
**Learning:** Found non-semantic HTML tags (`div` and `span`) used for interactive elements with `onClick` handlers (e.g., logo, alliance pills, navigation links). These elements lack implicit keyboard accessibility and screen reader support without complex ARIA configurations.
**Action:** Replace `div`/`span` tags that act as click targets with semantic `button` elements, and apply explicit focus styling (using Tailwind's `focus-visible:` utilities) to enhance keyboard navigation visibility.
