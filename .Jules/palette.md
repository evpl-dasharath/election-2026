## 2024-06-01 - [Composite Input Accessibility]
**Learning:** Composite elements (like an input nested inside a div with an icon) need parent-level focus visualization so the entire hit area appears active, and decorative icons must be hidden from screen readers.
**Action:** Use Tailwind's `focus-within:` on the wrapper container instead of `focus:` on the raw input. Apply `aria-hidden="true"` to decorative icons (like "⌕") alongside explicit `aria-label`s on the inputs themselves.
