# Noor Grammar School & Academy — Demo Website

**Niche:** School / Academy (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Note:** All names, numbers, results, fees, testimonials and photos are sample/demo content, clearly labelled on the page.

## Design (Quality Rule)
- Fully 3D design: layered-gradient hero banner with parallax orbs and tilt-on-hover photo,
  3D cards (depth, layered shadows, hover lift + pointer tilt), 3D pressable buttons
- Beautiful navy / teal / gold colour scheme; names and prices stay clearly readable
- Real photos from Unsplash (`images.unsplash.com`) with gradient fallbacks and
  `onerror` hiding, so the design never breaks if an image fails to load
- Fully responsive (mobile / tablet / laptop), smooth mobile-app-like feel,
  sticky header, mobile hamburger menu

## Pages (all working, hash routing)
- **Home** (`#home`) — 3D hero, animated stats counters, class cards with photos/fees,
  why-choose-us cards, board results band, sample testimonials carousel (prev/next/dots, auto-play)
- **About** (`#about`) — story, mission/vision, journey timeline, principal's message, sample teacher profiles
- **Classes** (`#classes`) — class finder: live search + level filter chips
  (Early Years / Primary / Middle / Matric / Academy), 8 class cards with sample fees,
  "Apply" buttons that pre-fill the admission form
- **Admissions** (`#admissions`) — 4 steps, admission enquiry form with validation,
  fee calculator, FAQ accordion, "Meri Enquiries" saved list
- **Gallery** (`#gallery`) — photo grid with full-screen lightbox
  (prev/next/close buttons, keyboard Esc + arrow keys, click-outside to close)
- **Contact** (`#contact`) — contact info, map card with Google Maps link,
  message form with validation, copy-number button

Navigation switches pages via JavaScript, updates the URL hash, opens the correct
page from a direct hash link, and highlights the active menu item. No dead links
or buttons — every control works.

## Working Features (demo full-stack feel)
- **Admission enquiry form** — full validation (name, Pakistani mobile format,
  student age, class, optional email), inputs sanitized, submission saved to
  `localStorage` and shown in the **"Meri Enquiries"** list with per-item delete
  and delete-all
- **Fee calculator** — class select, siblings slider (20% off 2nd child, 30% off
  3rd+), transport and academy add-ons, annual-payment 10% tuition discount;
  live monthly/annual/admission-fee totals, plus a WhatsApp button that sends
  the calculated estimate
- **Class finder** — instant search/filter with result count and reset
- **Contact form** — validation, saved to `localStorage`, one-tap WhatsApp follow-up
- **FAQ accordion**, **testimonials carousel**, **animated stats counters**,
  scroll-reveal animations, back-to-top button, toast notifications
- **Floating WhatsApp + call buttons** on sample number 0300-1234567
  (`https://wa.me/923001234567` with prefilled text)

## Security
- No secrets, keys or passwords anywhere in the code
- Form inputs validated and sanitized; user data is only ever inserted with
  `textContent` (never `innerHTML`)
- Content-Security-Policy meta tag allowing only Google Fonts, Unsplash images
  and the inline CSS/JS the page needs
- SEO meta title/description/Open Graph, semantic HTML, aria labels

## Real Client Version (important)
- The real client version will have a proper **backend, admin panel and database**
  (enquiries/messages will be stored server-side, not in the browser)
- All secrets (database passwords, API keys, email credentials) will live in a
  private **`.env`** file on the server — **never in a public GitHub repo**
- Sample name, fees, results, photos and phone number will be replaced with the
  client's real details
