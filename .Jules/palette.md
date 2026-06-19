
## 2024-06-25 - Accessible Composite Search Inputs
**Learning:** This app frequently uses a custom design pattern for search bars: a wrapper `div` containing a decorative icon (magnifying glass) and a borderless `input` element with `outline-none`. This hides the default focus state. Furthermore, these search bars are built without accessible labels or hiding the decorative icon from screen readers.
**Action:** When creating or modifying these composite inputs, apply `focus-within:ring-2` (and optionally a border color change via `focus-within:border-*`) to the wrapper `div` to restore keyboard focus visibility. Additionally, ensure the input has an `aria-label` and the decorative icon has `aria-hidden="true"`.
