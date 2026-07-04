## 2024-07-24 - Semantic Navigation and Buttons
**Learning:** React navigation elements and site logos frequently use `<div>` or `<span>` tags coupled with `onClick` handlers, which fail to communicate structure to screen readers and omit native keyboard support.
**Action:** Always replace `<div>`/`<span>` based navigational menus with `<nav aria-label="...">` containing `<button>` (or `<a>`) tags, explicitly set `aria-current="page"` for the active item, and verify visible keyboard focus rings (`focus-visible:`).
