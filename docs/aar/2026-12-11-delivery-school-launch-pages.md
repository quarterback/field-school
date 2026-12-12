# AAR: delivery.school launch pages

Date: December 11, 2026
Branch: main

## What was asked

Put the delivery.school launch home and archive from the design canvas online, as a working version ahead of the final.

## What shipped

- `index.html` replaced with the launch home: masthead, introduction with the East Detroit screenshot, curriculum color band, how exercises work diagram with exercise control, the Absaroka Business Exchange and East Detroit map screenshots, organizational training band with the training email, archive photographs, contact and announcement signup, footer.
- `past-events/index.html` replaced with the archive: all 39 programs from 2019 to 2026 grouped by year.
- `assets/css/delivery.css`: font faces and the responsive rules shared by both pages.
- Three PP Neue Montreal font files and three screenshots (East Detroit operations, Absaroka Business Exchange, East Detroit map) added under `assets/`.

## Decisions

- Markup and copy come straight from the canvas after the no slop pass, so the live pages match what Ron reviewed. Layout styles stay inline as they were on the canvas.
- The archive keeps the `/past-events/` address so existing links still work; the nav labels it Archive.
- The site is on Vercel, which does not process Netlify Forms, so the announcement signup opens an email to ron@ronbronson.com (subject "Delivery School announcements") until an email service is chosen.
- Organizational training links to training@delivery.school, which does not exist yet.
- The purpleshirts page and the older design system stylesheets are untouched.

## Checks

- Served the folder locally and loaded both pages at 1440px and 390px: no console errors, no failed requests, all fonts and images loaded, no sideways scroll.
- Follow up commit: asset and page links switched to relative paths so the pages work on any host and when published as a hosted preview page. Checked the preview: styles, fonts and images load, and the nav reaches the archive.

## Open items

- Buy delivery.school, point it at the Vercel project, and set up training@delivery.school.
- Choose an email service for the announcement signup and replace the mailto form action.
- PP Neue Montreal needs a commercial license from Pangram Pangram before the site is public.
- Step labels in the exercise diagram are placeholder wording.
- Photographs are reused from Ron's other sites and are meant to be replaced.
