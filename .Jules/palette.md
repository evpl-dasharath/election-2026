## 2024-05-15 - [Navigation Semantic HTML and Accessibility]
**Learning:** Found an existing pattern of using generic `<div>` and `<span>` elements for primary navigation actions (`onClick`) without proper semantic elements or focus visibility, making the header difficult to traverse for screen reader and keyboard users.
**Action:** Always prefer native semantic elements like `<button>` or `<a>` with `href` for navigation and actions, using `aria-current` to denote the active page and ensuring focusability through Tailwind's `focus-visible:` utilities.
