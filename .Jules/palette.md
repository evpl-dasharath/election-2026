## 2024-06-25 - Search Bar Accessibility Pattern
**Learning:** Composite search bars (where an icon and an input are grouped inside a container) lack clear visual focus state when tabbing if focus styles are only on the invisible input element. Screen readers may also read out unlabelled inputs or decorative icons inconsistently.
**Action:** Always use Tailwind's `focus-within:` utilities (e.g., `focus-within:ring-2`) on the parent container of composite inputs. Ensure the actual `<input>` has an explicit `aria-label`, and decorative elements (like search icons) have `aria-hidden="true"`.
