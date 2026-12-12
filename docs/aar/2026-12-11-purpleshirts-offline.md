# AAR: purpleshirts taken off delivery.school

Date: December 11, 2026
Branch: main

## What was asked

Take purpleshirts off the delivery.school site until Ron launches it.

## What shipped

- Removed the Purple Shirts footer link from the home page and the archive.
- Added `.vercelignore` so Vercel leaves out `purpleshirts/`, the purpleshirts mark, `design-system/` (its tokens name Purple Shirts), `docs/` and the README. The files stay in the repo.

## Checks

- Searched every served file for Purple Shirts, purpleshirts and Expeditionary Digital Service. After the ignore rules, none remain on the deployed site.
- After deploy, confirmed the purpleshirts page and the design system tokens return not found on field-school.vercel.app.

## Open items

- Remove the `purpleshirts/` line from `.vercelignore` only if the page should be served from this project; otherwise copy it into the purpleshirts.org repo at launch.
