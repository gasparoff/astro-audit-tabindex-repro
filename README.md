# Astro dev toolbar audit: `tabindex="-1"` reproduction

1. `npm install`
2. `npm run dev` and open the page
3. Open the Audit app in the dev toolbar

`<main id="main" tabindex="-1">` (a skip link target) is reported as "Invalid `tabindex` on non-interactive element".
