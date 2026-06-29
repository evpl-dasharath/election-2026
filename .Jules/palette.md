## 2025-02-22 - Search input focus states and accessibility
**Learning:** Decorative search icons inside search inputs cause screen reader noise if not explicitly hidden with `aria-hidden="true"`. Focus tracking is ambiguous when the containing element is styled as a pill without distinct focus indicators.
**Action:** Added `focus-within:ring-2 focus-within:ring-ink/20 focus-within:border-ink/30` directly on search input wrappers to signal focus properly on keyboard navigation and styled `aria-label` properties on inputs directly. Marked visual icons with `aria-hidden="true"`.
