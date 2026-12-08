# SERC Site

Astro 6 static site for Southeastern Reptile Conservation (southeastreptile.org), a Virginia 501(c)(3) rehabilitating native reptiles and amphibians in Hampton Roads.

## Build

- Node >= 22.12.
- `npm run dev` (localhost:4321), `npm run build` (to `dist/`).
- **This repo is public.** Deploy configuration, redirects, and private links are kept out of it. Never commit hosting names, project IDs, private document links, invite links, or anything in `.env`. Private URLs needed at build time are read from environment variables.

## Structure

- `src/layouts/Layout.astro`: nav, footer, `<head>` (SEO meta, JSON-LD, analytics), date guard script.
- `src/pages/`: one file per page; blog posts in `src/pages/blog/`.
- `src/data/posts.js`: blog metadata, newest first (blog index + homepage feature).
- `src/data/events.js`: events with ISO dates plus date helpers (`/events`, homepage banner and card).
- `src/content/species/*.json`: field guide data (turtles, snakes, frogs-toads, salamanders), each with `inatTaxonId`. Loaded by direct import, not content collections.
- `src/styles/global.css`: all design tokens and shared classes (`.btn*`, `.post-card*`, `.tag`, `.section`). Pages use inline styles or a scoped `<style>` block.
- `public/images/`: images (lowercase filenames). `public/guides/`: self-hosted PDFs.

## Pages and nav

Home, About (with Speaking and outreach), Our rehabilitators (`/rehabilitators`), Our patients (`/wildlife`), Field guide (`/species`, `/species/[id]`), Turtle Watch, Software (`/open-source`), Blog, Events, Volunteer, Rehabber resources (noindex), Contact, Donate, Merch, Triage, Intake, Privacy, Sign up (`/signup`, email list), 404.

Nav: Home · About ▾ (About us, Our rehabilitators, Events, Volunteer) · Our patients · Field guide ▾ (Species ID, Turtle Watch) · Software · Blog · Rehabbers (`/rehabber-resources`) · Contact, plus a Support ▾ button (Donate, Merch). Software, Blog, and Rehabbers stay top-level on purpose. Below 1300px the links collapse to the hamburger (icons and Support stay); below 768px those hide too. A new top-level item adds ~100px and a new social icon ~30px; prefer a dropdown, and re-measure before adding either. Social icons: iNaturalist, Instagram, YouTube, X, Facebook (also listed in the homepage and contact `sameAs`). Footer links Email updates (`/signup`), Rehabber resources, and Privacy.

## Conventions

- **No em dashes** in body copy. Use commas, colons, periods, parentheses.
- **Never use the word "roadkill."** Say "hit by car" or "car strike"; it reads as disturbing to our audience.
- **Keep animal locations generic** (nests, rescues, releases): anti-poaching. City or county level at most. Venue addresses for public events are fine.
- **Photos must not carry location metadata.** Run `npm run images` after adding photos. It resizes anything in `public/images` wider than 2000px, recompresses files over 400 KB in place, and strips EXIF/GPS metadata from any photo that has it (`scripts/optimize-images.mjs`, uses sharp). Images are cached for 30 days, so renaming a replaced image is safer than overwriting it.
- **Lowercase image and file names.**
- **No affiliate or commercial links** outside Donate, Merch, and the noindexed rehabber page. The Chewy storefront link there pays a commission, so it carries `rel="sponsored"` and a disclosure.
- SERC accepts **venomous snakes**; do not add copy saying otherwise.
- Titles get ` | SERC` appended unless they already contain "SERC". Pass `noindex={true}` for pages that should stay out of search; also add them to the sitemap `filter` in `astro.config.mjs`.

## Layout features

- Analytics with a delegated click tracker: `event_link_click` (`data-track="event-link"`, carries `event_title`), `donate_click`, `wishlist_click`, `text_click`, `email_click`, `contact_submit`. The intake iframe is not tracked.
- Date guard (inline script after `<main>`): hides any `[data-hide-after="YYYY-MM-DD"]` once that local day passes and reveals `[data-empty-for="<list id>"]` when its list is empty. Used by events and the "Upcoming" pill on talks.
- `<head>` has robots, geo, canonical, and OG/Twitter meta.

## Content recipes

- **Blog post**: create `src/pages/blog/<slug>.astro` from an existing post; add an entry to the top of `src/data/posts.js`.
- **Event**: add to `src/data/events.js` (`title`, ISO `date`, `venue`, `city`, `description`; optional `endDate`, `time`, `address`, `partners[]`, `url` + `urlLabel`, `image` + `imageAlt`, `type`). Upcoming events render in full; the homepage shows the soonest as a banner above the hero and a card below the Donate band. When nothing is upcoming the homepage banner becomes a standing "Found an injured animal? Text us" strip. Past events move to a compact "Past events" archive on `/events` (`SHOW_PAST`, `pastEvents()`). Each event emits `Event` JSON-LD on `/events`.
- **Talk**: edit `talks` at the top of `src/pages/about.astro` (`event`, `format`, ISO `date` or `date: null` + `year`, optional `eventFull`, `title`, `titleHtml` for italic binomials, `time`, `location`, `url` + `urlLabel`). Newest first; future dates get an "Upcoming" pill.
- **Press**: edit `press` in `src/pages/about.astro` (`title`, `outlet`, ISO `date`, `url`, optional `author`, `note`). Renders as "In the news" (`/about#press`), newest first.
- **Short links**: some pages link to stable short paths (for example `/guides/...` and `/talks/...`). Their destinations are configured at deploy time, not in this repo.

## Page notes

- **Intake** (`/intake`): third-party public report form in an iframe. Nothing is stored on this site. Small print under the form links to `/privacy#animal-reports`; keep the two consistent.
- **Privacy** (`/privacy`): `effectiveDate` constant at top; update when text changes.
- **Sign up** (`/signup`): email-list page for event sign-in sheets and QR codes. `SIGNUP_FORM_URL` at top takes the embed URL of the sign-up form; while empty, the page shows a mailto button. Promise is updates a few times a year, no spam, unsubscribe any time; keep copy consistent with Privacy `#email-updates`.
- **Our rehabilitators** (`/rehabilitators`): `people` array at top (name, `funTitle`, `roles[]`, `city`, `image`, `imageAlt`, `focus` for object-position). Card photos are 1000x1250 crops with the same mild desaturation. Intentionally minimal: no permit categories, no bios. Fun titles are part of the voice.
- **Volunteer** (`/volunteer`): transporter-first page; closes by pointing prospective rehabilitators to `/contact`.
- **Rehabber resources** (`/rehabber-resources`): Chewy storefront link (`CHEWY_STOREFRONT_URL`), guides, and an optional library section behind `SHOW_LIBRARY` whose URL comes from the `LIBRARY_URL` environment variable.
- **Turtle Watch**: client-side map from iNaturalist and OpenStreetMap Overpass; constants at the top of `src/pages/turtle-watch/index.astro`.
- **Field guide**: species pages via `getStaticPaths()`; photos load client-side from iNaturalist by taxon ID.
- Unknown URLs render the 404 page.
