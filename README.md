# field-school

Placeholder sites for the Expeditionary Delivery School and purpleshirts (Expeditionary Digital Service), built on the Expeditionary Delivery School design system. Plain HTML and CSS with no build step, so the folder deploys as is on Netlify or Vercel.

- `index.html`: delivery.school
- `purpleshirts/index.html`: the purpleshirts page, ready to copy into the purpleshirts.org repo
- `assets/css/tokens.css`: colours, spacing, type and font faces, generated from `design-system/tokens.json`
- `assets/css/eds.css`: the design system's components
- `assets/fonts/`: Hasköy, Sprat and Apfel Grotezk, each under the SIL Open Font License (licences alongside)
- `assets/img/`: placeholder photographs and favicons
- `east-detroit/`: the East Detroit class prototype, unchanged
- `docs/aar/`: after action records

The signup forms carry Netlify Forms attributes. On Vercel they need an email service's form action instead.
