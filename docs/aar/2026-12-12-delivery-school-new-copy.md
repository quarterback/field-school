# AAR: delivery.school copy revision

Date: December 12, 2026
Branch: main

## What was asked

Ron supplied new copy for the delivery.school home page, led by "Advancing the practice of mission engineering."

## What shipped

- Home page rebuilt around Ron's copy, as written: introduction, Program with four areas (Commissioning technology, Engineering with AI, Data and institutions, Operational exercises — OTTER), Participating, Program 2027, Archive and Contact.
- Nav is now Program, Participating, Archive, Contact on both pages.
- Removed sections the new copy replaces: the five area curriculum, the How exercises work diagram (its labels were placeholder wording) and Organizational training. The two training environment screenshots stay under the Program areas, and the training email button moves into Participating.
- Fixed three archive nav links that still pointed at mockup file names and broke on the live site.
- Pages are now generated from the design canvas by one build step, so the relative paths, the mailto signup and the removal of Purple Shirts carry over on every rebuild.

## Checks

- Loaded the home page at 1440px and 390px: no failed requests or errors, no sideways scroll.
- Confirmed every archive link resolves to a page in the repo.

## Open items

- The "Send an inquiry" and "Email us about training" links use training@delivery.school, which does not exist yet.
