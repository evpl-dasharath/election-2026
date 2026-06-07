## 2025-06-07 - Add accessibility standard
**Learning:** There are numerous search inputs across the application (in `HomePage.tsx`, `ConstituencyPage.tsx`, `HistoryPage.tsx`, etc) that lack `aria-label`s, which is critical for screen reader users to understand the purpose of the input field. The decorative search icons also do not have `aria-hidden="true"`.
**Action:** Add `aria-label` to all input fields and `aria-hidden="true"` to decorative search icons.
