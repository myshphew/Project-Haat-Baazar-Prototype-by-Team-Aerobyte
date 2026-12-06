# Haat Bazar

### A Digital National Haat for Fresh Food

Haat Bazar is a digital agricultural marketplace that connects farmers directly with households, restaurants, and local shops across Bangladesh.

Our goal is to make agricultural trading more transparent, improve farmers' access to buyers, and reduce post-harvest food waste through better coordination of supply and demand.

## Key Features

- Farmer and buyer registration
- Agricultural product listings
- Transparent pricing
- Order placement and management
- Product grading and quality verification
- Scheduled collection and delivery
- Bangla-language accessibility

> **Note:** These are the full product's planned features. The local prototype below implements a subset as UI (listings, transparent pricing, order placement, Bangla UI) — registration, product grading and scheduled collection/delivery are not built yet.

## Technology Stack

- Frontend: HTML, CSS, JS
- Backend: Not developed yet
- Database: Not connected yet

## Project Status

Currently under development as part of the Aethermind 2026 National Innovation Challenge.

## Local prototype

Two separate, responsive HTML/CSS prototypes (no build step, no framework, no backend):

- `buyer/` — buyer marketplace (6 pages)
- `farmer/` — farmer portal (4 pages)

### Open locally

Open `index.html` at the project root — it shows two cards, one per portal, with the file path visible below each card. Or open `buyer/index.html` / `farmer/index.html` directly. No install or server required.

### File structure

``` text
haat-baazar-prototype/
├── index.html                   Portal chooser — start here (two cards, links below)
├── Haat Bazar Logo.png          Logo — brand mark and favicon (all 10 pages)
├── images/vegetables/           Real vegetable photos (5), shared by every page
│   ├── palong-shak.jpg  gajar.jpg  tomato.jpg  alu.jpg  begun.jpg
├── buyer/
│   ├── index.html               Home: search, category chips, filters, product grid
│   ├── product.html             Product detail: farmer selection, quantity, add to cart
│   ├── cart.html                Cart: live totals, remove, empty state
│   ├── checkout.html            Checkout: address, payment (sample), order summary
│   ├── confirmation.html        Order confirmation
│   ├── profile.html             Buyer profile with sample orders
│   └── styles.css
└── farmer/
    ├── index.html               আজ (Today): next-day collection prep, earnings, stock preview
    ├── listings.html            মজুত (Stock): status filters, inline quantity updates
    ├── upload.html              পণ্য যোগ করুন (Add produce): image, vegetable, kg, optional price
    ├── profile.html             Farmer profile, earnings, payment history, edit dialog
    └── styles.css
```

### Pages

**Buyer:** home (search + horizontally scrollable category chips + filter chips + real vegetable photos with a live empty state), product detail (closest and alternative farmers, ★ rating, quantity stepper), cart (live subtotal/total), checkout, order confirmation, profile (sample orders).

**Farmer:** আজ (next-day collection notice + ready-checklist + earnings strip + stock preview), মজুত (status filters + inline quantity updates + live stats), পণ্য যোগ করুন (image, predefined vegetable list, kg, optional price), profile (earnings, payment history, edit dialog).

### Design and assets

- Entire UI text is Bengali (`lang="bn"`). Fonts: Manrope + Noto Sans Bengali (Google Fonts; system sans-serif fallback).
- Modern Roots palette: deep green `#244d35`, gold `#e8c75a`, rice `#f5f1e6`, leaf `#77966c`, terra `#c76f45`.
- Real produce photos from `images/vegetables/` — product cards, detail page, cart thumbnails and farmer listing icons all reference the same file, so the same vegetable looks identical everywhere. (Category chips intentionally keep emoji.)
- Cart icon is inline SVG; the logo (`Haat Bazar Logo.png`) is the brand mark and favicon on every page.
- Mobile-first: buyer pages switch to a desktop layout at 700px; the farmer portal shows its sidebar at 760px (fixed bottom bar below that). Buyer pages have no bottom nav — everything lives in the top bar.
- Category chips are horizontally scrollable on mobile and left-aligned at all widths; the selected chip gets a soft-green fill + green border + green text (shape and colour, not colour alone).
- Accessibility baseline: ≥44px primary touch targets, visible focus outline, `aria-label` on icon links, `role="radiogroup"` for farmer selection, `aria-live` status counter on the ready-checklist.

### Sample data and limitations

- All prices, farmers, quantities, dates, earnings and orders are sample data; the UI labels it **নমুনা** (sample).
- Delivery ৳40 is a **নমুনা হিসাব** (sample calculation); payment options (cash on delivery / mobile financial services) are placeholders — the payment and delivery model is still an open decision.
- The collection time ("প্রায় সকাল 8:30", ~8:30 AM) is an agent-provided estimate, not guaranteed — the UI says so explicitly.
- The cart shows items from multiple farmers — the multi-farmer cart rule is undecided (sample only).
- Forms and buttons are a visual prototype; there is no backend, authentication, order processing, payment or data persistence.

### Verification

All 10 pages checked at 390px and 1024px: no horizontal overflow, no text below 12px, tap targets ≥40px (except label-wrapped inputs), all images load.

**Related document:** see [`agents.md`](agents.md) for the product requirements and open decisions — Section 16 documents the prototype's current state and file map.

## Team

**Team Aerobyte**

- Abdullah Al-Mashrif — Military Institute of Science and Technology
- Md Mushfique Hussain — BRAC University
- Jarin Subha Parsha — Military Institute of Science and Technology
- Madeha Nower Pushon — BRAC University

---

> Connecting Farmers, Markets, and Communities.
