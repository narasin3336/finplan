# UI/UX & Refactoring Guidelines

When creating or redesigning web pages or UI components (HTML, CSS, Tailwind, Vue, React):

1. Preserve existing logic first:
   - Do not modify, rename, or remove existing variables, state, props, event handlers, or conditional rendering unless explicitly requested.
   - Refactor layout, styling, spacing, and typography cleanly without breaking behavior.

2. Avoid generic AI web aesthetics:
   - Dark mode is allowed, but use neutral charcoal tones, not purple/blue neon gradients
   - Avoid hollow marketing buzzwords (e.g., "Unleash", "Revolutionize", "Next-Gen", "Elevate", "Seamless").

3. Apply an editorial / Swiss minimalist aesthetic:
   - Favor warm off-white or crisp light neutral backgrounds, deep charcoal text, and subtle hairline borders (`1px solid`) over heavy shadows.
   - Keep accents restrained to a single color for primary actions and active states.
   - Use asymmetric layouts, generous whitespace, and varied section structures.
   - Dark mode is the primary theme: keep the `<html>` background, `theme-color` meta, and manifest colors matching it so no white bars appear on mobile.

4. Typography & data readability:
   - Establish clear heading hierarchy and readable body spacing.
   - Left-align text, right-align numbers (use tabular numerals when helpful), and keep form/table labels direct and practical.
   - Ensure responsive behavior across mobile and desktop viewports.