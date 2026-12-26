# Noor Grammar School & Academy — Demo Website (A1 Redesign, 26 Dec 2026)

**Niche:** School / Academy (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Live base:** https://muhammadaliprofser.github.io/school-demo/
**Note:** All names, numbers, results, fees, testimonials and photos are sample/demo
content, clearly labelled on the page. Sample phone: 0300-1234567.

> **This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.**

> The previous design was rejected because it did not look like a real website.
> This redesign answers that brief: a full-bleed real-photo hero, layered 3D
> depth, glass cards, an announcement ticker, real photos in every section and
> complete A-to-Z working features. All copy is in professional English.

## Skill Packs — ideas taken from each pack (techniques only, no copied code)

No repository code was run or copied. Only ideas and techniques were studied and
then rewritten from scratch in this single-file codebase.

- **MengTo 3D Web Skills** (`mengto-3d-web-skills`, sub-skill *add-mouse-driven-orbit*
  + glass-controls index): **damped pointer parallax** in the hero — the mouse
  target is smoothed (lerp) in the frame loop so separate depth layers (photo
  background, orbs, glass cards) move by different amounts and the scene never
  looks like a flat poster; on touch devices an authored centre pose is used and
  `pointerleave` returns to centre. The inset rim-light and layered shadow on
  glass buttons/cards also come from here.
- **Agami Design Skills** (`agami-ui` + `agami-motion`): a "designed, not
  AI-generated" quality floor — design tokens (`:root` variables), every state
  handled (hover/focus/active/press/error/success), WCAG contrast, a
  focus-visible ring, authored motion beats (hero badge, headline, CTAs and
  trust chips rising in stagger), animated counters, and with
  `prefers-reduced-motion` all motion stops while the content stays fully readable.
- **Oil UI** (`oil-ui`): one clear **design north star** — "premium school
  prospectus + cinematic campus tour" — with every layer (colour, type, photo,
  motion) serving it; restraint throughout: any element that does not contribute
  is removed; phone-first visual hierarchy checked at 375/768/1024/1440 breakpoints.
- **UI/UX Pro Max** (`ui-ux-pro-max`): the colour/typography system — refined
  navy/teal/gold tokens, Fraunces (display serif) paired with Plus Jakarta Sans,
  44px+ touch targets, one primary CTA per viewport, 150–300ms hover transitions,
  SVG icons (no emoji icons), mobile-first responsive layout.
- **Walk-In** (`walk-in`): "take the visitor inside the place" — the hero opens
  over a full-bleed campus/classroom photo and the "Step Inside" photo-stack
  section (one large photo, one smaller overlapping photo, a floating chip)
  creates the feeling of being on campus, ending in a single conversion action
  (Apply / WhatsApp / Visit). Light parallax is used instead of film/scrub so
  loading stays fast.
- **Marketing Skills** (`marketing-skills`, CRO/copywriting/SEO ideas): a clear
  value proposition plus social proof (results/fee glass cards, trust chips) in
  the first viewport, offers in the announcement ticker (admissions, sibling
  discount, scholarship), a CTA after every section, WhatsApp-first conversion
  for parents in Pakistan, and meta title/description/canonical/OG tags.
- **Immersive 3D Website** (`immersive_3d_website`): spectacle and readability
  together — deep 3D only in the hero, while listings (classes/fees) keep depth,
  tilt and shadow with names and fees always large and clear; sample content is
  labelled; heavy assets load on intent (photos lazy, hero eager); a
  lite/reduced-motion path is included.

## New Design — Highlights

- **Announcement ticker** (marquee) at the very top: admissions, sibling
  discount, academy timings, WhatsApp number — pauses on hover.
- **Full-bleed photo hero** (92vh): a real classroom photo background, animated
  gradient mesh (navy/teal/gold), grid overlay, 3 floating 3D orbs, mouse
  parallax depth layers, floating **glass cards** (A+ Results, fee from,
  Admissions Open), staggered headline animation, wave divider, scroll hint.
- **Stats band:** a navy gradient card overlapping below the hero, with animated
  counters (850+ students, 45 teachers, 96% pass rate, 18 years — sample).
- **3D throughout:** pressable 3D buttons (edge shadow + press depth),
  tilt-on-hover photo cards, fee badges as rotated gold pills, 3D icon wells,
  glass result cards over a photo background, a photo-stack collage and a
  timeline with gold year orbs.
- **Real photos in every section:** 16 unique Unsplash photos (classroom,
  students, library, sports, campus, labs) — the hero is eager at `w=1920`, the
  rest use `loading="lazy"`, all carry alt text, and an `onerror` gradient
  fallback means the design never breaks. No illustrated placeholder frames.
- **Scroll reveal** animations (IntersectionObserver), page-switch animation,
  testimonial carousel (prev/next/dots/auto), FAQ accordion.
- **Fully responsive:** mobile (burger menu, floating round WhatsApp/call
  buttons), tablet and laptop — no horizontal overflow or clipping at any width
  (`overflow-x: clip` on html/body, container max-widths, grid children allowed
  to shrink, hero heading scales down on small screens).
- **Compact cookie banner:** a small card fixed in the bottom-left corner
  (max 340px wide, 320px on mobile) that never covers the hero CTA buttons.
- Sample content is labelled everywhere; the footer carries the credit
  **"Demo website by Muhammad Ali — Web Developer"**.

## Pages (all working, hash routing)

- **Home** (`#home`) — 3D photo hero, stats counters, 4 class photo cards,
  why-choose-us, campus photo-stack, board results band, testimonials, CTA band
- **About** (`#about`) — photo hero banner, story, mission/vision, photo-stack,
  journey timeline, principal's message, sample teacher profiles
- **Classes** (`#classes`) — class finder: live search + level filter chips
  (Early Years / Primary / Middle / Matric / Academy), 8 class photo cards with
  sample fees, and "Apply" buttons that pre-fill the admission form
- **Admissions** (`#admissions`) — 4 steps, admission enquiry form + validation,
  "My Enquiries" saved list, fee calculator, documents/timings/scholarship
  cards, FAQ accordion
- **Gallery** (`#gallery`) — 8-photo mosaic grid, full-screen lightbox
  (prev/next/close, keyboard Esc + arrows, click-outside close, counter)
- **Contact** (`#contact`) — contact info cards, campus photo map card with a
  Google Maps link, message form + WhatsApp deep link, copy-number button

Navigation switches pages by hash, a direct hash link opens the correct page and
the active menu item is highlighted. `href="#"` count is zero — no dead links
or buttons.

## Working Features (full-stack feel in the demo)

- **Admission enquiry form** — validation (name, Pakistani mobile format,
  student age 3–18, class required, optional email), inputs sanitized, saved to
  `localStorage`, shown in the **"My Enquiries"** list with per-item delete and
  delete-all, plus a WhatsApp deep link on success
- **Fee calculator** — class select, siblings slider (2nd child 20% off,
  3rd+ 30% off), transport + academy add-ons, 10% annual-payment tuition
  discount, live monthly/annual/admission totals, and sending the estimate on
  WhatsApp
- **Class finder** — live search + level chips + reset + empty state
- **Contact form** — validation, saved in the browser, WhatsApp message
  auto-composed
- **Gallery lightbox, FAQ, testimonials, counters, toast, back-to-top**
- **Floating WhatsApp + call buttons** on the sample number 0300-1234567

## Security

- No password, API key or secret anywhere in the code (scan clean)
- A hidden honeypot field `website_hp` in every form (spam protection)
- User data is inserted only via `textContent` (never `innerHTML`)
- Content-Security-Policy meta: only Google Fonts, Unsplash images and inline
  CSS/JS are allowed
- An analytics placeholder comment in the head — **no fake GA ID**; the script
  will be added only when the client provides their own GA4 Measurement ID

## Website Checklist — status (after the 26 Dec 2026 redesign)

1. [x] `sitemap.xml` (home/privacy/terms, absolute URLs) + `robots.txt`
2. [x] Privacy Policy page (`privacy.html`, meta + canonical + credit)
3. [x] Terms and Conditions page (`terms.html`, meta + canonical + credit)
4. [x] Cookie consent banner — compact bottom-left corner card, Accept/Decline,
   choice saved in `localStorage` (`noor-demo-cookie-choice`), Privacy link in
   the banner
5. [x] Secrets hidden from the front end — scan clean, no credentials in code
6. [x] Social preview image `og-image.svg` (1200×630) + OG/Twitter meta with
   absolute URLs
7. [ ] Force HTTPS — publish step: in the GitHub repo Settings → Pages enable
   "Enforce HTTPS" (this cannot be done from code; it must be checked at
   publish time)
8. [x] Mobile responsive (mobile/tablet/laptop breakpoints, no horizontal
   overflow)
9. [x] Meta title + description (index + privacy + terms + 404)
10. [x] Custom `404.html` (noindex, home/admissions links, credit, English copy)
11. [x] Alt text on every image (28 static + gallery JS images)
12. [x] Compressed images (Unsplash `q=75`, sized `w=` params)
13. [x] Fast loading — single file, hero eager, other photos lazy, fonts
    preconnected
14. [x] Colour contrast — deep muted text, navy on white, dark text on gold
15. [x] `favicon.svg` linked on all pages
16. [x] Zero broken links — `href="#"` = 0, every hash link points to an
    existing page
17. [x] Form validation (both forms, inline error messages)
18. [x] Spam protection — honeypot `website_hp` in both forms
19. [x] Analytics placeholder comment — no fake ID

Extras: canonical URL, `scroll-margin-top:118px` (sticky header overlap fix),
footer Privacy/Terms links, CSP meta, reduced-motion support.

## Validation (26 Dec 2026)

- HTML tag balance: PASS (no unclosed or stray tags)
- JS `node --check`: PASS; every element ID referenced in JS exists
- `sitemap.xml` well-formed XML: PASS
- Dead links: `href="#"` zero; duplicate IDs zero
- Alt text: on all images; lazy loading on everything except the hero
- Secrets scan: clean
- Language scan: all copy in English, zero Roman Urdu words

## Real Client Version (important)

- The client's final website will be built on **WordPress** with hosting, an
  admin panel and a database (enquiries/messages saved on the server, not in
  the browser)
- All credentials (database, API, email) will live in a private **`.env`** —
  **never in a public GitHub repo**
- Sample names, fees, results, photos and the phone number will be replaced
  with the client's real details

## Files

`index.html` (single-file site), `privacy.html`, `terms.html`, `404.html`,
`favicon.svg`, `og-image.svg`, `sitemap.xml`, `robots.txt`, `README.md`
