# AAR: delivery.school and purpleshirts placeholder pages

Date: December 4, 2026
Branch: delivery-school-placeholders

## What was asked

Build the two placeholder pages approved on the design canvas, delivery.school and purpleshirts, in this repo, replacing the retired Strategic Weather Field School page.

## What shipped

- `index.html` for delivery.school on the Reading theme: EDS mark and two links, the school's name as the title, Ron's standfirst and two paragraphs word for word, one photograph, a Get in touch signup band, and a footer on the Night theme.
- `purpleshirts/index.html` on the Velvet theme: the purpleshirts mark as the opening, one photograph, a Join the effort signup band and a footer linking to the school.
- `assets/css/tokens.css` generated from the design system's `tokens.json` (copied to `design-system/tokens.json`), and `assets/css/eds.css`, the design system's component stylesheet, both unchanged from the system.
- 19 font files (Hasköy, Sprat, Apfel Grotezk) with their OFL licences, two placeholder photographs and two SVG favicons.
- Removed: the Strategic Weather `index.html` and its four YWFT demo font files.

## Decisions

- Copy is taken from the canvas as Ron saved it. Bracketed copy slots that were still empty (the colophon line and the purpleshirts meta line) were left out so no brackets ship.
- Follow up commit: Ron's purpleshirts standfirst added word for word under the mark, and as the page description.
- Photographs are placeholders reused from Ron's other repos: the workshop at the easels (dev-site) and the team on the airfield (2026-site archive). Both are meant to be replaced.
- The purpleshirts page lives at `/purpleshirts/` here because the live purpleshirts.org repo was not in this session; it is ready to copy across. Its link to the school is relative (`/`) and needs the full school address once moved.
- The school's purpleshirts links point to https://purpleshirts.org.
- Signup forms use Netlify Forms attributes because the host is not chosen yet; on Vercel they need an email service's form action.

## Checks

- Rendered both pages at 1440px and 390px wide from a local server: no console errors, no failed requests, layout matches the canvas.

## Open items

- Real photographs for both pages.
- Choose Netlify or Vercel and wire the signup forms to match.
- Copy the purpleshirts page into its own repo and set its link to the school's full address.
