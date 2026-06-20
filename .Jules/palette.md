## 2023-10-27 - Accessible Composite Search Bars
**Learning:** Adding a `focus-within` utility class on a parent element makes composite elements (like an input with a decorative icon in a shared border container) more accessible and visually clearer when navigating with a keyboard.
**Action:** Use `focus-within:ring-2 focus-within:ring-ink transition-shadow` on the wrapping container of search inputs. Make sure to also hide decorative text or icons with `aria-hidden="true"` and add a descriptive `aria-label` to the `<input>` element itself.
