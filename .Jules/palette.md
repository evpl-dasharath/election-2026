## 2026-06-14 - Accessible Composite Search Bars
**Learning:** Found multiple instances where search inputs were missing labels and their wrapper divs lacked focus indicators. Custom UI components like search inputs with icons require the `focus-within` pattern to properly show focus states when the internal input is active.
**Action:** When building composite UI elements like search bars, use Tailwind's `focus-within:` utility on the parent container to indicate keyboard focus, ensure inputs have explicit `aria-label`s, and mark decorative icons with `aria-hidden="true"`.
