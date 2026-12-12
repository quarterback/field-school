# field-school

Placeholder sites for the Expeditionary Delivery School and purpleshirts (Expeditionary Digital Service), built on the Expeditionary Delivery School design system. Plain HTML and CSS with no build step, so the folder deploys as is on Netlify or Vercel.

- `index.html`: delivery.school launch home
- `past-events/index.html`: the delivery.school archive, 2019 to 2026
- `assets/css/delivery.css`: fonts and responsive rules for the two delivery.school pages
- `purpleshirts/index.html`: the purpleshirts page, ready to copy into the purpleshirts.org repo. Left out of the Vercel deploy by `.vercelignore` until purpleshirts launches
- `assets/css/tokens.css`: colours, spacing, type and font faces, generated from `design-system/tokens.json`
- `assets/css/eds.css`: the design system's components
- `assets/fonts/`: Hasköy, Sprat and Apfel Grotezk, each under the SIL Open Font License (licences alongside), and PP Neue Montreal from Pangram Pangram, which needs a commercial license for a live site
- `assets/img/`: placeholder photographs, exercise environment screenshots and favicons
- `east-detroit/`: the East Detroit class prototype, unchanged
- `docs/aar/`: after action records

The site deploys on Vercel. The delivery.school announcement signup opens an email to ron@ronbronson.com until an email service is chosen; swap its form action for that service then. The `.vercelignore` file also keeps the design system tokens, the purpleshirts mark, `docs/` and this README off the live site. The purpleshirts page here still carries Netlify Forms attributes and needs the same change before it ships.
