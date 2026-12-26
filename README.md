# Noor Grammar School & Academy — Demo Website (A1 Redesign, 26 Dec 2026)

**Niche:** School / Academy (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Live base:** https://muhammadaliprofser.github.io/school-demo/
**Note:** All names, numbers, results, fees, testimonials and photos are sample/demo
content, clearly labelled on the page. Sample phone: 0300-1234567.

> User ne purana design reject kiya tha ("real website lagni chahiye") — ye redesign
> usi order par hai: full-bleed real-photo hero, layered 3D depth, glass cards,
> announcement ticker, har section mein asal photos, A to Z working features.

## Skill Packs — kis pack se kya idea liya (copy nahi, techniques apne code mein)

Koi repo code run ya copy nahi kiya gaya. Sirf ideas/techniques parh kar apne
single-file code mein dobara likhe gaye hain.

- **MengTo 3D Web Skills** (`mengto-3d-web-skills`, sub-skill *add-mouse-driven-orbit*
  + glass-controls index): hero mein **damped pointer parallax** — mouse target ko
  frame loop mein smooth (lerp) karke alag-alag depth layers (photo background,
  orbs, glass cards) ko mukhtalif miqdar mein hilana, taake scene flat poster ki
  tarah na lage; touch par authored centre pose; `pointerleave` par wapis centre.
  Glass buttons/cards par inset rim-light + layered shadow ka idea bhi yahin se.
- **Agami Design Skills** (`agami-ui` + `agami-motion`): "designed, not
  AI-generated" floor — design tokens (`:root` variables), har state handled
  (hover/focus/active/press/error/success), WCAG contrast, focus-visible ring,
  authored motion beats (hero badge → headline → CTAs → trust chips staggered
  rise), animated counters, `prefers-reduced-motion` par sab motion band aur
  content phir bhi pura readable.
- **Oil UI** (`oil-ui`): ek wazeh **design north star** — "premium school
  prospectus + cinematic campus tour" — aur har layer (colour, type, photo,
  motion) usi ki taraf; restraint: jo element contribute nahi karta woh hatao;
  phone-first visual hierarchy check (375/768/1024/1440 breakpoints).
- **UI/UX Pro Max** (`ui-ux-pro-max`): colour/typography system — refined
  navy/teal/gold tokens, Fraunces (display serif) + Plus Jakarta Sans pairing,
  44px+ touch targets, ek primary CTA per viewport, hover transitions 150–300ms,
  SVG icons (emoji icons nahi), mobile-first responsive.
- **Walk-In** (`walk-in`): "visitor ko jagah ke andar le jao" — hero full-bleed
  campus/classroom photo ke upar khulta hai, "Step Inside" photo-stack section
  (bari photo + chhoti overlapping photo + floating chip) campus ka ehsaas deta
  hai, aur aakhir mein ek hi conversion action (Apply / WhatsApp / Visit).
  Film/scrub ki jagah halki parallax rakhi taake load tez rahe.
- **Marketing Skills** (`marketing-skills`, CRO/copywriting/SEO ideas): pehle
  viewport mein wazeh value proposition + social proof (results/fee glass cards,
  trust chips), announcement ticker mein offer (admissions, sibling discount,
  scholarship), har section ke baad CTA, WhatsApp-first conversion (Pakistan
  parents ke liye), meta title/description/canonical/OG tags.
- **Immersive 3D Website** (`immersive_3d_website`): spectacle + readability
  dono — gehri 3D sirf hero mein, listing (classes/fees) mein depth/tilt/shadow
  lekin naam aur fees hamesha bari aur saaf; sample content labelled; heavy
  cheez intent par (photos lazy, hero eager); lite/reduced-motion path.

## Naya Design — khaas baatein

- **Announcement ticker** (marquee) sab se upar: admissions, sibling discount,
  academy timings, WhatsApp number — hover par ruk jata hai.
- **Full-bleed photo hero** (92vh): asal classroom photo background, animated
  gradient mesh (navy/teal/gold), grid overlay, 3 floating 3D orbs, mouse
  parallax depth layers, floating **glass cards** (A+ Results, fee from,
  Admissions Open), staggered headline animation, wave divider, scroll hint.
- **Stats band** hero ke neeche overlap karta hua navy gradient card, animated
  counters (850+ students, 45 teachers, 96% pass, 18 years — sample).
- **3D har jagah:** pressable 3D buttons (edge shadow + press depth), tilt-on-hover
  photo cards, fee badges rotated gold pills, 3D icon wells, glass result cards
  photo background par, photo-stack collage, timeline gold year orbs.
- **Asal photos har section mein:** 16 unique Unsplash photos (classroom,
  students, library, sports, campus, labs) — hero eager `w=1920`, baqi
  `loading="lazy"`, sab par alt text, `onerror` par gradient fallback (design
  kabhi tootta nahi). Koi illustrated placeholder frame nahi.
- **Scroll reveal** animations (IntersectionObserver), page-switch animation,
  testimonial carousel (prev/next/dots/auto), FAQ accordion.
- **Fully responsive:** mobile (burger menu, floating WhatsApp/call gol buttons),
  tablet, laptop — koi horizontal overflow nahi.
- Sample content har jagah labelled; footer mein
  **"Demo website by Muhammad Ali — Web Developer"** credit.

## Pages (all working, hash routing)

- **Home** (`#home`) — 3D photo hero, stats counters, 4 class photo cards,
  why-choose-us, campus photo-stack, board results band, testimonials, CTA band
- **About** (`#about`) — photo hero banner, story, mission/vision, photo-stack,
  journey timeline, principal's message, sample teacher profiles
- **Classes** (`#classes`) — class finder: live search + level filter chips
  (Early Years / Primary / Middle / Matric / Academy), 8 class photo cards with
  sample fees, "Apply" buttons admission form pre-fill karte hain
- **Admissions** (`#admissions`) — 4 steps, admission enquiry form + validation,
  "Meri Enquiries" saved list, fee calculator, documents/timings/scholarship
  cards, FAQ accordion
- **Gallery** (`#gallery`) — 8-photo mosaic grid, full-screen lightbox
  (prev/next/close, keyboard Esc + arrows, click-outside close, counter)
- **Contact** (`#contact`) — contact info cards, campus photo map card with
  Google Maps link, message form + WhatsApp deep link, copy-number button

Navigation hash se page switch karti hai, direct hash link sahi page kholta hai,
active menu item highlight hota hai. `href="#"` zero — koi dead link/button nahi.

## Working Features (demo full-stack feel)

- **Admission enquiry form** — validation (name, Pakistani mobile format,
  student age 3–18, class required, optional email), inputs sanitized,
  `localStorage` mein save, **"Meri Enquiries"** list mein per-item delete +
  delete-all, success par WhatsApp deep link
- **Fee calculator** — class select, siblings slider (2nd child 20% off,
  3rd+ 30% off), transport + academy add-ons, annual-payment 10% tuition
  discount, live monthly/annual/admission totals, estimate WhatsApp par bhejna
- **Class finder** — live search + level chips + reset + empty state
- **Contact form** — validation, browser mein save, WhatsApp message auto-compose
- **Gallery lightbox, FAQ, testimonials, counters, toast, back-to-top**
- **Floating WhatsApp + call buttons** sample number 0300-1234567 par

## Security

- Code mein koi password/API key/secret nahi (scan clean)
- Har form mein hidden honeypot `website_hp` (spam protection)
- User data sirf `textContent` se insert hota hai (`innerHTML` nahi)
- Content-Security-Policy meta: sirf Google Fonts + Unsplash images + inline
  CSS/JS allowed
- Analytics placeholder comment head mein — **koi jhoota GA ID nahi**; asal
  client apna GA4 Measurement ID dega tab script add hoga

## Har Website Checklist — status (26 Dec 2026 redesign ke baad)

1. [x] `sitemap.xml` (home/privacy/terms, absolute URLs) + `robots.txt`
2. [x] Privacy Policy page (`privacy.html`, meta + canonical + credit)
3. [x] Terms and Conditions page (`terms.html`, meta + canonical + credit)
4. [x] Cookie consent banner — Accept/Decline, choice `localStorage`
   (`noor-demo-cookie-choice`) mein save, Privacy link banner mein
5. [x] Secrets front-end se hide — scan clean, koi credential code mein nahi
6. [x] Social preview image `og-image.svg` (1200×630) + OG/Twitter meta
   absolute URLs ke saath
7. [ ] Force HTTPS — publish step: GitHub repo Settings → Pages mein
   "Enforce HTTPS" (code se nahi hota; publish ke waqt lazmi check karein)
8. [x] Mobile responsive (mobile/tablet/laptop breakpoints)
9. [x] Meta title + description (index + privacy + terms + 404)
10. [x] Custom `404.html` (noindex, home/admissions links, credit)
11. [x] Har image par alt text (28 static + gallery JS images)
12. [x] Compressed images (Unsplash `q=75`, sized `w=` params)
13. [x] Tez load — single file, hero eager, baqi photos lazy, fonts preconnect
14. [x] Colour contrast — gehra muted text, safed par navy, gold par dark text
15. [x] `favicon.svg` sab pages mein linked
16. [x] Broken links zero — `href="#"` = 0, saare hash links maujood pages par
17. [x] Form validation (dono forms, inline error messages)
18. [x] Spam protection — honeypot `website_hp` dono forms mein
19. [x] Analytics placeholder comment — jhoota ID nahi

Extra: canonical URL, `scroll-margin-top:118px` (sticky header overlap fix),
footer Privacy/Terms links, CSP meta, reduced-motion support.

## Validation (26 Dec 2026)

- HTML tag balance: PASS (koi unclosed/stray tag nahi)
- JS `node --check`: PASS; JS ke saare element ID references maujood
- `sitemap.xml` well-formed XML: PASS
- Dead links: `href="#"` zero; duplicate IDs zero
- Alt text: sab images par; lazy loading hero ke ilawa sab par
- Secrets scan: clean

## Real Client Version (important)

- Asal client version mein proper **backend, admin panel aur database** hoga
  (enquiries/messages server par save hongi, browser mein nahi)
- Saari credentials (database, API, email) private **`.env`** mein hongi —
  **kabhi public GitHub repo mein nahi**
- Sample naam, fees, results, photos aur number client ki asal details se
  replace honge

## Files

`index.html` (single-file site), `privacy.html`, `terms.html`, `404.html`,
`favicon.svg`, `og-image.svg`, `sitemap.xml`, `robots.txt`, `README.md`
