# Haat Baazar --- Project Context

> **Purpose of this document:** A durable product and UX brief for human
> and AI agents working on the Haat Baazar web application. Treat
> confirmed requirements as the source of truth. Anything labelled
> **Proposed** is a useful working recommendation, not a finalized
> product decision.
>
> **Prototype note:** A static HTML/CSS prototype implementing much of
> this brief lives in the same repository (`buyer/`, `farmer/`,
> `images/`, `Haat Bazar Logo.png`). Section 16 documents exactly what
> the prototype does, which decisions it has merely placeholdered, and
> how it is verified. Do not mistake prototype choices for confirmed
> product decisions.

## 1. Product Overview

**Haat Baazar** is an AgriTech marketplace concept for Bangladesh. The
name draws from the traditional *haat* (local market) and *bazaar*
(marketplace). The product aims to connect farmers directly with
consumers, reducing intermediary margins and the price gaps that can
separate farm-gate prices from consumer prices.

The initial product is a **web application with two dedicated
interfaces**:

1.  **Buyer / Client Marketplace** --- for people who want to discover
    and purchase vegetables.
2.  **Farmer Portal** --- for farmers who want to list available
    produce, manage availability, and understand upcoming demand and
    collections.

The platform's central model is that each farmer has a virtual shop.
Farmers publish produce and quantities; buyers discover produce, compare
price and origin, and place orders. The product should make the
transaction and fulfilment process understandable to people with
different levels of digital literacy.

### Product goals

-   Make locally available vegetables easy to discover and purchase.
-   Give farmers a straightforward way to publish produce and manage
    availability.
-   Improve price and origin transparency between farmers and buyers.
-   Support both individual and bulk purchasing as the product matures.
-   Communicate order, delivery, or collection expectations clearly.
-   Keep the experience approachable for users who are not highly
    tech-savvy.

### Product principles

-   **Mobile-first:** Design for phone screens first, then scale up to
    tablet and desktop.
-   **Simple and legible:** Avoid dense interfaces, unnecessary steps,
    and jargon.
-   **Two purposeful experiences:** Buyer and farmer tasks are
    different; do not force both roles into one generic dashboard.
-   **Trust through transparency:** Show price, quantity, production
    location, farmer/shop identity, and fulfilment information wherever
    relevant.
-   **Progressive complexity:** Keep the first actions simple; expose
    more advanced management features only when needed.
-   **Accessible interaction:** Use clear labels, large touch targets,
    readable typography, and understandable status messages.

## 2. Users and Roles

### 2.1 Buyer / Client

A consumer who visits the marketplace to find vegetables and place an
order.

Primary needs: - Find a vegetable quickly through search, categories, or
subcategories. - Understand the product, price, and where it was
produced. - Identify the closest farmer or compare alternative
farmers. - Add products to a cart and complete checkout. - Understand
what happens after placing an order.

### 2.2 Farmer

A producer who uses the farmer portal to offer available vegetables.

Primary needs: - Register and get access to the farmer portal. - Add a
vegetable using a simple, guided form. - State how many kilograms are
available and, where supported, set a price. - Review and update active
listings and availability. - See an understandable summary of listings,
estimated earnings, and expected payment date. - Read the next-day
demand/collection notice, including required vegetables, quantities, and
estimated collection time provided by an agent.

### 2.3 Platform agent / operations role

An agent is referenced in the farmer workflow as the source of estimated
collection time and the person/process that prepares the next-day
vegetable requirement notice.

**Not yet specified:** whether agents use a dedicated dashboard, enter
information manually, or communicate the notice through another
operations tool. Do not assume an agent portal is part of the first
release.

### 2.4 Admin

An admin role was considered in the broader product concept for
verification, moderation, order support, disputes, transactions,
delivery coordination, and analytics.

**Status:** broader concept / future operational capability. Detailed
admin screens and permissions have not yet been defined.

### 2.5 Business / bulk buyer

Bulk purchasing and business buyers are part of the broader concept, but
a separate business-buyer interface and workflow have not been
confirmed.

**Recommendation:** keep bulk quantity purchasing in mind when designing
quantity controls and product data, but do not create a separate role or
navigation branch without a product decision.

## 3. Core Product Scope

### 3.1 Buyer marketplace --- confirmed direction

-   Marketplace home page with brand identity, cart, and profile access.
-   Prominent search.
-   Hero heading and supporting text.
-   Vegetable categories and subcategories.
-   Vegetable listing grid.
-   Product cards show an image, title, price, and production-location
    chips.
-   Product detail page with photo, title, description, and price.
-   Closest-farmer dropdown, with alternative farmers available for
    comparison.
-   Ratings.
-   Add-to-cart action.
-   Checkout, order confirmation, and delivery-related messaging.

### 3.2 Farmer portal --- confirmed direction

-   Farmer registration / onboarding.
-   Simplified dashboard.
-   Summary/table for total listings, estimated earnings, and payment
    date.
-   Produce upload form with:
    -   Image
    -   Predefined vegetable name
    -   Available quantity in kilograms
    -   Optional price
-   Listing and availability management.
-   Notice board / "Today's List" showing:
    -   Vegetables required for the next day
    -   Required quantity in kg
    -   Estimated collection time provided by an agent

### 3.3 Broader concept / later capabilities

These are part of the wider Haat Baazar vision, but should not be
silently treated as launch requirements:

-   AI-powered price intelligence.
-   AI farming assistant.
-   Advanced farmer analytics.
-   Full order management and communication tools.
-   Dedicated business-buyer experience.
-   Comprehensive admin operations for verification, disputes, delivery,
    and analytics.
-   More advanced delivery/collection selection and tracking.

## 4. Information Architecture and Sitemap

The following sitemap is a **proposed first-pass information
architecture** based on the confirmed screens and flows. Exact URLs and
authentication rules are not yet finalized.

``` text
HAAT BAAZAR
│
├── Buyer Marketplace
│   ├── Home /
│   │   ├── Search
│   │   ├── Categories
│   │   │   └── Category / Subcategory results
│   │   └── Vegetable listing grid
│   │
│   ├── Browse / Search Results
│   │   ├── Search results
│   │   ├── Category results
│   │   └── Subcategory results
│   │
│   ├── Product Details /products/:productId
│   │   ├── Product information
│   │   ├── Farmer selection / alternatives
│   │   ├── Ratings
│   │   └── Add to cart
│   │
│   ├── Cart /cart
│   │   ├── Cart items
│   │   └── Quantity / item updates
│   │
│   ├── Checkout /checkout
│   │   ├── Order summary
│   │   ├── Delivery / collection information [details TBD]
│   │   └── Place order
│   │
│   ├── Order Confirmation /orders/:orderId/confirmation
│   │
│   ├── Orders /orders [proposed]
│   │   └── Order Details /orders/:orderId [proposed]
│   │
│   └── Account / Profile [proposed]
│       ├── Profile details
│       └── Account access / sign in / registration [TBD]
│
├── Farmer Portal
│   ├── Farmer Registration /farmer/register
│   ├── Farmer Sign In /farmer/login [proposed]
│   └── Farmer Workspace /farmer
│       ├── Dashboard /farmer/dashboard
│       │   ├── Total listings
│       │   ├── Estimated earnings
│       │   └── Payment date
│       │
│       ├── My Listings /farmer/listings
│       │   ├── Add Produce /farmer/listings/new
│       │   ├── Edit Listing /farmer/listings/:listingId/edit [proposed]
│       │   └── Availability management
│       │
│       └── Notice Board / Today's List /farmer/today
│           ├── Next-day vegetable requirements
│           ├── Required quantities (kg)
│           └── Estimated collection time
│
└── Platform Operations [future / undefined]
    ├── Agent tools [not specified]
    └── Admin tools [not specified]
```

### Prototype file map (as built)

The prototype is flat-file: no routes, no auth, no dynamic URLs. The
proposed sitemap above maps onto these files as follows:

| Proposed screen | Prototype file |
|---|---|
| Portal chooser (entry point) | `index.html` at the project root — two cards, file path visible below each |
| Home (search, categories, grid) | `buyer/index.html` |
| Browse / search results | filtered inline on `buyer/index.html` (no separate page) |
| Product details | `buyer/product.html` (single sample product) |
| Cart | `buyer/cart.html` |
| Checkout | `buyer/checkout.html` |
| Order confirmation | `buyer/confirmation.html` |
| Orders / order details | sample list inside `buyer/profile.html#orders` |
| Account / profile | `buyer/profile.html` (registration / sign-in not built) |
| Farmer registration / sign in | **not built** — portal opens directly at "আজ" |
| Dashboard | `farmer/index.html` ("আজ") |
| My Listings | `farmer/listings.html` ("মজুত") |
| Add produce | `farmer/upload.html` |
| Notice board / Today's List | embedded in `farmer/index.html` ("আজ"), not a separate page |
| Farmer profile / earnings | `farmer/profile.html` |
| Agent / admin tools | not built |

### Navigation model

**Buyer navigation — implemented in the prototype:** top bar only, no
bottom nav. Brand (logo) left; search field on the home page; cart and
profile actions right. Checkout and confirmation pages show the brand
alone. `justify-content: space-between` on the topbar shell keeps
logo-left / contents-right on every page.

**Farmer navigation — implemented in the prototype:** three items —
**আজ** (dashboard / today), **মজুত** (stock & listings), **পণ্য যোগ
করুন** (add produce) — plus profile via the avatar. Desktop ≥760px uses
a left sidebar; below that a fixed bottom bar. The prototype has no
separate notice-board nav item; the next-day collection notice lives on
আজ.

**Still proposed for the real product:** a clear role entry point
routing users to the correct experience, and any account /
registration / sign-in navigation (TBD, Section 12). Keep buyer and
farmer navigation visually and structurally distinct.

## 5. Buyer Experience --- User Journey

### Main purchase journey

1.  Buyer opens the marketplace home page.
2.  Buyer searches for a vegetable or browses categories/subcategories.
3.  Buyer scans product cards showing image, name, price, and production
    location.
4.  Buyer opens a product detail page.
5.  Buyer reviews product details and chooses the closest farmer or an
    alternative farmer.
6.  Buyer checks the price and ratings, then adds the desired quantity
    to the cart.
7.  Buyer reviews the cart and proceeds to checkout.
8.  Buyer reviews the order and available delivery/collection
    information.
9.  Buyer places the order.
10. Buyer sees an order confirmation with clear next-step / delivery
    messaging.

### Buyer journey diagram

``` text
Home
  |
  +--> Search ------------------+
  |                             |
  +--> Category                 |
         |                      |
         +--> Subcategory       |
                |               |
                +---------------+
                        |
                 Product Results
                        |
                 Product Details
                        |
              Choose Farmer / Option
                        |
                   Add to Cart
                        |
                      Cart
                        |
                    Checkout
                        |
                   Place Order
                        |
                Order Confirmation
```

## 6. Buyer Wireframes --- Low Fidelity

These are structural wireframes, not final visual designs. They describe
content hierarchy and layout intent. Adapt exact spacing and component
behaviour responsively.

### 6.1 Marketplace home --- mobile-first

``` text
┌──────────────────────────────────┐
│ HAAT BAAZAAR              [Cart] │
│                           [User] │
├──────────────────────────────────┤
│                                  │
│  Fresh vegetables,               │
│  closer to your home.            │
│  Supporting farmers directly.    │
│                                  │
│  ┌────────────────────────────┐  │
│  │ Search vegetables...   [⌕]│  │
│  └────────────────────────────┘  │
│                                  │
│  Categories              See all │
│  [Leafy] [Root] [Fruit] [Other]  │
│                                  │
│  Subcategories (contextual)     │
│  [Spinach] [Lettuce] [Cabbage]   │
│                                  │
│  Available vegetables            │
│  ┌──────────────┐ ┌────────────┐ │
│  │ Product image│ │Product image│ │
│  │              │ │            │ │
│  │ Tomato       │ │ Potato     │ │
│  │ ৳ / kg       │ │ ৳ / kg     │ │
│  │ [Origin chip]│ │[Origin chip]│ │
│  └──────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌────────────┐ │
│  │ Product card │ │Product card│ │
│  └──────────────┘ └────────────┘ │
│                                  │
├──────────────────────────────────┤
│ [Home]       [Browse]      [Cart]│
└──────────────────────────────────┘
```

**Layout notes** - Header: brand on the left; cart and profile on the
right. - Hero: concise value proposition, followed by a prominent search
field. - Categories and subcategories: horizontally scrollable on narrow
screens if necessary. - Listing grid: two columns on mobile where card
content remains readable; expand columns on wider screens. - Each
product card must make the product name and price easy to scan.
Production location appears as a compact chip.

### 6.2 Search / category results

``` text
┌──────────────────────────────────┐
│ [←]  Search vegetables...   [⌕] │
├──────────────────────────────────┤
│ Category: Vegetables             │
│ [All] [Leafy] [Root] [Seasonal]  │
│                                  │
│ Sort / Filter [optional TBD]     │
│                                  │
│ ┌──────────────┐ ┌─────────────┐ │
│ │ Product image│ │Product image│ │
│ │ Tomato       │ │ Potato      │ │
│ │ ৳ / kg       │ │ ৳ / kg      │ │
│ │ [Location]   │ │ [Location]  │ │
│ └──────────────┘ └─────────────┘ │
│                                  │
│ ┌──────────────┐ ┌─────────────┐ │
│ │ Product card │ │Product card │ │
│ └──────────────┘ └─────────────┘ │
└──────────────────────────────────┘
```

**Open decision:** whether sorting and filters (price, location,
availability, rating) are required in the MVP. Keep the layout
extensible without presenting unconfirmed filters as implemented
requirements.

### 6.3 Product details

``` text
┌──────────────────────────────────┐
│ [←] Product details        [Cart]│
├──────────────────────────────────┤
│ ┌──────────────────────────────┐ │
│ │                              │ │
│ │        Product photo         │ │
│ │                              │ │
│ └──────────────────────────────┘ │
│                                  │
│ Tomato                           │
│ ৳ XXX / kg                       │
│ [Production location chip]       │
│                                  │
│ Product description              │
│ Short, useful product information│
│                                  │
│ Choose a farmer                  │
│ ┌──────────────────────────────┐ │
│ │ Closest farmer          [⌄]  │ │
│ │ Farmer / location / price    │ │
│ └──────────────────────────────┘ │
│ Other available farmers          │
│ [Farmer option] [Farmer option]  │
│                                  │
│ Ratings / reviews                │
│ ★ Rating summary                 │
│                                  │
│ Quantity                         │
│ [ − ]       1 kg       [ + ]     │
│                                  │
│ ┌──────────────────────────────┐ │
│ │          Add to cart         │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

**Interaction notes** - Farmer selection must communicate that the buyer
is choosing a source for the produce. - Show alternative farmers
clearly; do not hide the fact that price or location may vary. -
Quantity unit and pricing basis must be explicit (for example, per
kg). - Rating presentation should not imply verified reviews unless the
platform has a verification mechanism.

### 6.4 Cart

``` text
┌──────────────────────────────────┐
│ [←] Your cart                    │
├──────────────────────────────────┤
│ Cart items                       │
│ ┌──────────────────────────────┐ │
│ │ [Image] Tomato                │ │
│ │ Farmer / origin               │ │
│ │ ৳ price / kg                  │ │
│ │ [ − ]  quantity  [ + ] [Remove]│
│ └──────────────────────────────┘ │
│ ┌──────────────────────────────┐ │
│ │ [Image] Potato                │ │
│ │ Farmer / origin               │ │
│ │ ৳ price / kg                  │ │
│ │ [ − ]  quantity  [ + ] [Remove]│
│ └──────────────────────────────┘ │
│                                  │
│ Order subtotal           ৳ XXX   │
│ Delivery / collection    TBD     │
│ Total                    ৳ XXX   │
│                                  │
│ ┌──────────────────────────────┐ │
│ │          Checkout            │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

**Open decision:** whether a cart can contain products from multiple
farmers. This affects grouping, delivery/collection, and checkout logic.
Do not assume a single-farmer or multi-farmer cart until decided.

### 6.5 Checkout and confirmation

``` text
CHECKOUT
┌──────────────────────────────────┐
│ [←] Checkout                     │
├──────────────────────────────────┤
│ Order summary                    │
│ Items, quantities, selected farm │
│                                  │
│ Delivery / collection details    │
│ Address or collection point [TBD]│
│ Expected timing          [TBD]   │
│                                  │
│ Price summary                    │
│ Subtotal                         │
│ Fees (if any)                    │
│ Total                            │
│                                  │
│ [ ] Confirm order details        │
│ ┌──────────────────────────────┐ │
│ │          Place order         │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘

ORDER CONFIRMATION
┌──────────────────────────────────┐
│                                  │
│          [Success mark]          │
│                                  │
│        Order confirmed           │
│  Your order has been received.   │
│  Delivery / collection message   │
│  and next steps appear here.     │
│                                  │
│ [View order]   [Continue shopping]│
└──────────────────────────────────┘
```

The delivery/collection model, address fields, payment methods, and
timing rules are not yet specified. Use clear placeholders in prototypes
rather than inventing operational promises.

## 7. Farmer Experience --- User Journey

### Main farmer journey

1.  Farmer enters the farmer portal and registers.
2.  Farmer reaches a simplified dashboard.
3.  Farmer checks total listings, estimated earnings, and payment date.
4.  Farmer opens the listing area and adds produce.
5.  Farmer selects a predefined vegetable name, uploads an image, enters
    available kg, and optionally enters a price.
6.  Farmer reviews active listings and updates availability when needed.
7.  Farmer opens the notice board / Today's List.
8.  Farmer checks the next-day vegetable requirements, required kg, and
    agent-provided estimated collection time.

### Farmer journey diagram

``` text
Farmer Portal
     |
 Registration / Sign in
     |
  Dashboard
     |
     +--------------------+
     |                    |
 My Listings          Today's List
     |                    |
 View listings       Next-day demand
     |               Required kg
 Add produce         Collection estimate
     |
 Upload image
 Select vegetable
 Enter available kg
 Optional price
     |
 Save listing
     |
 Manage availability
```

## 8. Farmer Wireframes --- Low Fidelity

### 8.1 Farmer registration

``` text
┌──────────────────────────────────┐
│ HAAT BAAZAAR       Farmer Portal │
├──────────────────────────────────┤
│                                  │
│ Register as a farmer             │
│ Add your produce to the market.  │
│                                  │
│ Full name                        │
│ [____________________________]   │
│ Phone number                     │
│ [____________________________]   │
│ Location                         │
│ [____________________________]   │
│ Additional details [TBD]         │
│ [____________________________]   │
│                                  │
│ ┌──────────────────────────────┐ │
│ │       Create account         │ │
│ └──────────────────────────────┘ │
│ Already registered? Sign in     │
└──────────────────────────────────┘
```

**Important:** Name, phone, location, and any additional verification
fields are proposed form fields, not finalized requirements.
Registration method, identity verification, and approval process remain
undecided.

### 8.2 Farmer dashboard

``` text
┌──────────────────────────────────┐
│ HAAT BAAZAAR              [Menu] │
│ Farmer Dashboard                 │
├──────────────────────────────────┤
│ Welcome, [Farmer name]           │
│                                  │
│ ┌──────────────┐ ┌─────────────┐ │
│ │ Total        │ │ Estimated   │ │
│ │ listings     │ │ earnings    │ │
│ │     XX       │ │   ৳ XXXX    │ │
│ └──────────────┘ └─────────────┘ │
│                                  │
│ ┌──────────────────────────────┐ │
│ │ Expected payment date        │ │
│ │ [Date / status]              │ │
│ └──────────────────────────────┘ │
│                                  │
│ My listings             View all │
│ [Vegetable] [Qty] [Status]       │
│ [Vegetable] [Qty] [Status]       │
│                                  │
│ ┌──────────────────────────────┐ │
│ │       + Add new produce      │ │
│ └──────────────────────────────┘ │
│                                  │
│ Today's List / Notice Board     │
│ [View tomorrow's requirements]  │
├──────────────────────────────────┤
│ [Dashboard] [Listings] [Today]  │
└──────────────────────────────────┘
```

The dashboard should prioritize the three stated summary metrics: total
listings, estimated earnings, and payment date. Avoid adding complex
charts to the first version unless a real user need emerges.

### 8.3 Add produce

``` text
┌──────────────────────────────────┐
│ [←] Add produce                  │
├──────────────────────────────────┤
│ Upload product image             │
│ ┌──────────────────────────────┐ │
│ │       [ + Add image ]        │ │
│ └──────────────────────────────┘ │
│                                  │
│ Vegetable name                   │
│ [Select vegetable           [⌄]] │
│                                  │
│ Available quantity               │
│ [____________________] kg        │
│                                  │
│ Price (optional)                 │
│ [____________________] ৳ / kg    │
│                                  │
│                                  │
│ ┌──────────────────────────────┐ │
│ │          Save listing        │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

**Interaction notes** - Use a predefined vegetable selector rather than
requiring farmers to type arbitrary product names. - Make kg explicit in
the quantity field. - Clearly mark price as optional. - Provide upload
guidance and image preview/error states. - After saving, show a clear
confirmation and the new listing status.

### 8.4 My listings / availability management

``` text
┌──────────────────────────────────┐
│ My Listings               [+ Add]│
├──────────────────────────────────┤
│ [All] [Available] [Unavailable]  │
│                                  │
│ ┌──────────────────────────────┐ │
│ │ [Image] Tomato                │ │
│ │ Available: XX kg              │ │
│ │ Price: ৳ XX / kg              │ │
│ │ Status: Available             │ │
│ │ [Edit] [Update availability]  │ │
│ └──────────────────────────────┘ │
│                                  │
│ ┌──────────────────────────────┐ │
│ │ [Image] Potato                │ │
│ │ Available: XX kg              │ │
│ │ Status: Unavailable           │ │
│ │ [Edit] [Update availability]  │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

Listing status labels and actions are proposed interaction details to
support the confirmed requirement to manage listings and availability.
Final statuses and edit rules are TBD.

### 8.5 Notice board / Today's List

``` text
┌──────────────────────────────────┐
│ Today's List                     │
│ Next-day collection requirements │
├──────────────────────────────────┤
│ Collection date: [Tomorrow]      │
│                                  │
│ Estimated collection time        │
│ ┌──────────────────────────────┐ │
│ │ [Time provided by agent]     │ │
│ └──────────────────────────────┘ │
│                                  │
│ Vegetables required              │
│ ┌──────────────────────────────┐ │
│ │ Tomato             XX kg     │ │
│ │ Potato             XX kg     │ │
│ │ Spinach            XX kg     │ │
│ └──────────────────────────────┘ │
│                                  │
│ Please review the required       │
│ quantities and prepare produce.  │
│                                  │
│ [Acknowledgement action - TBD]   │
└──────────────────────────────────┘
```

The notice board is a high-priority farmer screen because it
communicates the next day's demand and expected collection. The
collection time must be represented as an estimate supplied by an agent,
not a guaranteed time.

## 9. UX and Visual Direction

Confirmed design preferences: - Mobile-first web app. - Minimal, clean,
modern interface. - Rounded borders / softened component edges. -
Accessible to both tech-savvy and non-tech-savvy users. - Clear
separation between buyer and farmer experiences.

Practical design guidance: - Use plain-language labels such as
"Available quantity" and "Today's List." - Use consistent units and
currency formatting; show kg and ৳ wherever relevant. - Avoid relying on
color alone for availability, order, or payment statuses. - Use large,
obvious primary actions. - Provide helpful empty, loading, error, and
success states. - Keep farmer forms short and guided. - Prefer real
produce imagery with consistent crop, aspect ratio, and quality. - Use
responsive grids for buyer discovery and readable stacked cards/tables
for farmer management. - If the product is intended for Bengali-first
farmer use, plan for Bengali localization and suitable Bengali
typography. This is a strong product consideration from the Bangladesh
context, but the language strategy has not been finalized.

### Design decisions in effect (prototype)

These are implemented in the prototype and should be treated as the
current visual baseline, while the language strategy (Section 12 #1)
remains open for the real product:

-   **Language:** the entire prototype UI is Bengali (`lang="bn"`),
    including navigation, forms, statuses and validation-free feedback
    copy. Numbers/prices use ৳ with Latin digits (৳35), dates use
    Bengali digits (০৩ ডিসেম্বর ২০২৬).
-   **Typography:** Manrope (Latin) + Noto Sans Bengali, loaded from
    Google Fonts with a system sans-serif fallback.
-   **Palette ("Modern Roots"):** deep green `#244d35`, gold `#e8c75a`,
    rice `#f5f1e6`, leaf `#77966c`, terra `#c76f45`, ink `#30332c`,
    muted `#77796f`, line `#e7e4da`, soft `#edf1e9`. Defined as CSS
    custom properties in both stylesheets.
-   **Breakpoints:** buyer desktop layout at ≥700px; farmer sidebar at
    ≥760px (fixed bottom bar below). Mobile-first base styles.
-   **Imagery:** real produce photos in `images/vegetables/` shared by
    product cards, product detail, cart thumbnails and farmer listing
    icons — one file per vegetable so the same produce looks identical
    everywhere. Category chips intentionally keep emoji.
-   **Icons:** cart icon is inline SVG (stroke `currentColor`), not
    emoji; the logo (`Haat Bazar Logo.png`) is the brand mark and
    favicon on all ten pages.
-   **Category row:** chip/pill styling (white, 1px border, 30px
    radius), horizontally scrollable on mobile with hidden scrollbar and
    scroll-snap, left-aligned at all widths, 44px touch height; selected
    chip gets soft-green background + green border + green text (shape
    and colour, not colour alone).
-   **Statuses:** never colour-only — text labels accompany colour
    (`মজুত আছে` / `মজুত নেই`, plus border/pill treatment).
-   **Accessibility baseline:** ≥44px primary touch targets, visible
    `:focus-visible` outline, `aria-label` on icon links, `role="radio"`
    group for farmer selection, `role="status" aria-live="polite"` for
    the live ready-checklist counter.

## 10. Data and Domain Concepts

The following are conceptual entities to guide product and technical
discussions. They are not a finalized database schema.

  --------------------------------------------------------------------------
  Entity                  Purpose                 Example fields to consider
  ----------------------- ----------------------- --------------------------
  User                    Account identity and    id, name, phone/email,
                          role                    role

  Farmer Profile          Farmer-specific         userId, location,
                          information             verification status

  Product / Vegetable     Predefined produce      id, name, category, image
                          catalogue               

  Farmer Listing          A farmer's offer for a  farmerId, productId,
                          vegetable               image, availableKg, price,
                                                  status

  Cart Item               A buyer's selected      listingId, quantityKg,
                          listing and quantity    priceSnapshot

  Order                   A buyer's purchase      buyerId, items, totals,
                                                  status, fulfilment details

  Rating / Review         Buyer feedback          orderId, buyerId,
                                                  farmer/listing reference,
                                                  rating, comment

  Collection Notice       Next-day demand         date, required
                          communicated to farmers vegetables/kg,
                                                  estimatedCollectionTime,
                                                  createdByAgent
  --------------------------------------------------------------------------

### Important domain distinctions

-   A **vegetable/product** is the catalogue item (e.g. tomato).
-   A **farmer listing** is a particular farmer's available offer for
    that vegetable, with its own quantity, price, and location.
-   A product detail page may show multiple farmer listings for the same
    vegetable.
-   The buyer's selected farmer/listing should remain identifiable
    through cart and checkout.
-   The farmer's available quantity should be treated as
    inventory/availability, not merely descriptive text.

## 11. Functional Requirements Checklist

These describe the real product, so the boxes stay unchecked until
behaviour actually exists. The static prototype in this repository
already provides **UI coverage** for most buyer and farmer items (see
Section 16 for the exact map) — UI coverage is not requirement
completion. Registration/sign-in and all operations items are not even
mocked yet.

### Buyer

-   [ ] View marketplace home.
-   [ ] Search vegetables.
-   [ ] Browse categories and subcategories.
-   [ ] View product listing grid.
-   [ ] View product image, name, description, price, and origin.
-   [ ] View closest farmer and alternative farmers.
-   [ ] View ratings.
-   [ ] Select quantity.
-   [ ] Add item to cart.
-   [ ] Update/remove cart items.
-   [ ] Review checkout summary.
-   [ ] Submit order.
-   [ ] View order confirmation and delivery/collection message.

### Farmer

-   [ ] Register for farmer access.
-   [ ] Sign in (exact flow TBD).
-   [ ] View dashboard summary.
-   [ ] View total listings.
-   [ ] View estimated earnings.
-   [ ] View payment date.
-   [ ] Upload produce image.
-   [ ] Select predefined vegetable name.
-   [ ] Enter available kg.
-   [ ] Optionally enter price.
-   [ ] View listings.
-   [ ] Manage listing availability.
-   [ ] View next-day vegetable requirements.
-   [ ] View required kg per vegetable.
-   [ ] View agent-provided estimated collection time.

### Operations / platform

-   [ ] Define who creates and publishes collection notices.
-   [ ] Define how agent-provided collection times are entered and
    updated.
-   [ ] Define farmer verification and listing moderation rules.
-   [ ] Define order fulfilment and support ownership.

## 12. Open Product Decisions

Resolve these before treating the information architecture or wireframes
as final:

1.  **Language:** Bengali-first, English-first, or bilingual? Is
    language selectable?
2.  **Account model:** Can one account act as both buyer and farmer, or
    are these separate registration paths?
3.  **Farmer onboarding:** What information and verification are
    required before listings become public?
4.  **Farmer location:** How is location captured and how is "closest
    farmer" calculated?
5.  **Pricing:** Is price always set by the farmer, suggested by the
    platform, or sometimes assigned by an agent? What happens when price
    is omitted?
6.  **Inventory:** Can a listing have multiple availability dates? How
    are quantities reserved or reduced after an order?
7.  **Cart composition:** Can a cart contain produce from multiple
    farmers?
8.  **Fulfilment:** Is the model home delivery, centralized collection,
    farmer pickup, or a combination?
9.  **Payments:** Cash on delivery, mobile financial services, online
    payment, or offline settlement? When are farmers paid?
10. **Orders:** Can buyers cancel or modify orders? What are the order
    statuses?
11. **Ratings:** Who can review, and only after what kind of completed
    transaction?
12. **Notice board:** Is the next-day list global, location-specific, or
    individually assigned to farmers?
13. **Collection time:** Is the time one shared estimate or
    farmer-specific? How are changes communicated?
14. **Agent workflow:** What interface or process does an agent use to
    publish requirements and collection estimates?
15. **Admin operations:** Which admin functions are necessary for the
    MVP?
16. **Bulk orders:** Are bulk quantities supported in the first release,
    and are there minimum order quantities?
17. **Delivery charges and pricing display:** How are fees calculated
    and shown before checkout?

## 13. MVP Boundary Recommendation

A practical first release can focus on the two confirmed user interfaces
and the minimum transaction loop.

**Buyer MVP** - Home, search, categories/subcategories, product
results. - Product details with farmer options and price/origin. - Cart,
checkout, order confirmation.

**Farmer MVP** - Registration/access. - Dashboard summary. - Add and
manage produce listings. - Today's List / next-day requirements notice.

**Operational dependency** - A reliable way for an authorized agent or
operator to create and update the next-day collection notice and
estimated collection time is required for the farmer notice-board
experience to be useful. The interface and permissions for this workflow
still need definition.

Defer advanced AI features, extensive analytics, a separate
business-buyer portal, and a fully featured admin suite until the core
marketplace and fulfilment model are validated.

## 14. Guidance for AI / Development Agents

When working on Haat Baazar:

1.  Treat this document's **confirmed direction** as the current product
    brief.
2.  Do not invent business rules for payment, delivery, farmer
    verification, inventory reservation, or multi-farmer checkout. Ask
    for a decision or clearly label a proposal.
3.  Preserve the distinction between the product catalogue and
    individual farmer listings.
4.  Keep buyer and farmer interfaces separate in navigation and task
    structure.
5.  Design mobile-first and test responsive layouts at narrow widths.
6.  Keep farmer workflows especially simple, with clear units, labels,
    and feedback.
7.  Make all price and quantity relationships explicit (e.g. ৳ per kg).
8.  Do not present estimated collection times as guaranteed.
9.  Do not claim that AI price recommendations, farming assistance, or
    advanced analytics are MVP features unless explicitly requested.
10. Use realistic sample content for prototypes, but label it as sample
    data.
11. Build accessible states: loading, empty, error, success,
    unavailable, and validation feedback.
12. Before implementing a feature that depends on an open decision in
    Section 12, surface the decision rather than silently choosing a
    business rule.

------------------------------------------------------------------------

## 15. Quick Reference

  -----------------------------------------------------------------------
  Area                                Current understanding
  ----------------------------------- -----------------------------------
  Product                             Bangladesh-focused AgriTech
                                      marketplace

  Name                                Haat Baazar

  Initial platform                    Web app

  Main interfaces                     Buyer marketplace + farmer portal

  Buyer home                          Branding, cart/profile, hero,
                                      search, scrollable category chips,
                                      filter chips, vegetable grid with
                                      real photos

  Prototype                           Static flat-file HTML/CSS, 10 pages
                                      (buyer 6, farmer 4), Bengali UI,
                                      vanilla inline JS, no backend

  Product card                        Image, title, price,
                                      production-location chip

  Product detail                      Photo, title, description, price,
                                      closest farmer + alternatives,
                                      ratings, cart action

  Buyer conversion                    Cart → checkout → order
                                      confirmation / delivery message

  Farmer dashboard                    Total listings, estimated earnings,
                                      payment date

  Farmer listing form                 Image, predefined vegetable,
                                      available kg, optional price

  Farmer operations                   Listing and availability management

  Farmer notice board                 Next-day vegetable demand, required
                                      kg, agent-provided estimated
                                      collection time

  Design                              Mobile-first, minimal, clean,
                                      modern, rounded, accessible;
                                      Modern Roots palette, Manrope +
                                      Noto Sans Bengali, buyer break
                                      700px / farmer break 760px

  Farmer terminology                  মজুত = stock/listings; আজ =
                                      dashboard with next-day collection
                                      prep; notice embedded in আজ

  Unresolved                          Language (product-wide), payments,
                                      fulfilment, account model,
                                      verification, agent/admin workflow,
                                      multi-farmer cart rules
  -----------------------------------------------------------------------

## 16. Prototype Implementation Status

A static HTML/CSS prototype implementing much of this brief lives in
this repository. It demonstrates **UI and interaction only** — it is
not the product, and nothing in it is persisted. Snapshot date:
05 December 2026.

### 16.1 File inventory

**Root**

-   `index.html` — self-contained portal chooser (inline styles, no
    dependency on the portal stylesheets): logo topbar, heading, two
    cards linking to `buyer/index.html` and `farmer/index.html`, with
    each file path visible and clickable below its card.

**Shared assets**

-   `Haat Bazar Logo.png` — brand mark (`<img class="brand-mark">`) and
    favicon on all 10 pages (referenced as `../Haat%20Bazar%20Logo.png`).
-   `images/vegetables/` — 5 shared photos: `palong-shak.jpg`,
    `gajar.jpg`, `tomato.jpg`, `alu.jpg`, `begun.jpg`. One file per
    vegetable, referenced by buyer cards/detail/cart and farmer
    listing icons (14 `<img>` references total), so the same produce
    looks identical everywhere.
-   `buyer/styles.css` (874 lines) and `farmer/styles.css` (784 lines)
    are separate stylesheets that duplicate the same `:root` tokens —
    keep them in sync when changing the palette.

**Buyer pages (6)**

| File | Contents and behaviour |
|---|---|
| `buyer/index.html` | Topbar (logo, search, cart SVG + badge, avatar), hero, 4 scrollable category chips, 5 filter chips, 5 product cards with real photos, search + category filtering with result count, "মুছুন" clear button, empty state |
| `buyer/product.html` | Breadcrumb, detail photo, ★ rating, farmer radiogroup (3 farmers with varying price/distance — selection updates unit price and button total), qty stepper (1–99 kg), add-to-cart, review panel, hidden sold-out notice template |
| `buyer/cart.html` | 2 sample rows from **different farmers**, qty steppers, remove, live subtotal/total (delivery ৳40 sample), empty state (SVG icon) |
| `buyer/checkout.html` | Delivery form (name/phone/address), payment select (COD + MFS, sample), order summary, confirm checkbox that gates the place-order button → confirmation page |
| `buyer/confirmation.html` | Success card with sample totals, links to orders / continue shopping |
| `buyer/profile.html` | Buyer card, 2 sample orders, menu including the cross-link to the farmer portal |

**Farmer pages (4)**

| File | Contents and behaviour |
|---|---|
| `farmer/index.html` | Greeting "শুভ দিন, রহিম", date pill ০৩ ডিসেম্বর ২০২৬, next-day collection notice (agent-estimate disclaimer, "প্রায় সকাল 8:30"), live ready-checklist (2 items / 65 kg, `role="status"`, "সব প্রস্তুত করেছি" button), earnings strip (৳8,450 · next ০৫ ডিসে ৳2,150), 2 stock preview cards with steppers |
| `farmer/listings.html` | Stats (সক্রিয় মজুত / মোট মজুত), status filter chips (সব / মজুত আছে / মজুত নেই), 4 listing cards with kg steppers, live status flip at 0 kg + stats recompute, empty state |
| `farmer/upload.html` | Image upload (optional), predefined vegetable select (7 options), available kg (required), price (optional) — "submit" just navigates to listings; nothing is saved |
| `farmer/profile.html` | Farmer card, earnings card, paid/due stats, payment history (3 rows), account info, edit `<dialog>` (open via ✎ or link, close via button/cancel/outside click, submit shows a non-persistence alert) |

**Not built at all:** registration / sign-in (either role), separate
orders page, notice-board page, agent tools, admin tools.

### 16.2 Terminology and wording fixed by the prototype

-   **মজুত** is the farmer-facing word for stock/listings everywhere —
    page title, sidebar nav, bottom nav, stats, status labels.
-   Status labels: `মজুত আছে` / `মজুত নেই`; buyer card badge
    `আজ মজুত নেই`.
-   Farmer nav: **আজ** · **মজুত** · **পণ্য যোগ করুন** (bottom bar shows
    `পণ্য যোগ`).
-   Notice title: **আগামীকালের সংগ্রহের প্রস্তুতি**.
-   Collection time is always framed as an agent estimate — displayed
    as "প্রায় সকাল 8:30" with the disclaimer "সময়টি এজেন্টের দেওয়া
    একটি আনুমান — নিশ্চিত সময় নয়।" Never present it as guaranteed.

### 16.3 Sample-data inventory (all labelled নমুনা in the UI)

-   Vegetables (buyer): পালং শাক ৳35, গাজর ৳55, পাকা টমেটো ৳45, আলু ৳30,
    বেগুন ৳40 — all per kg. (Farmer portal uses its own sample prices:
    পালং শাক ৳35, টমেটো ৳42, গাজর ৳50, আলু ৳28.)
-   Category counts: 12 / 18 / 24 / 9 items. Card farmer counts:
    ৩–৬ জন কৃষকের কাছ থেকে.
-   Farmers on the product page: রহিম উদ্দিন (সাভার, 2.4 কিমি, ★4.9,
    ৳35), আবদুল করিম (বিরুলিয়া, 5.1 কিমি, ★4.7, ৳32), ফাতেমা বেগম
    (আশুলিয়া, 7.8 কিমি, ★4.6, ৳36).
-   Cart: পালং শাক 1 কেজি (রহিম) + গাজর 2 কেজি (আবদুল) → উপমোট ৳145,
    ডেলিভারি ৳40, মোট ৳185.
-   Orders: #1042 ৳185 (01 ডিসে 2026), #1036 ৳175 (24 নভে 2026).
-   Earnings: this month ৳8,450; paid ৳6,300; due ৳2,150 on
    ০৫ ডিসেম্বর ২০২৬; history ৳3,100 (28 নভেম্বর) and ৳3,200
    (১৮ নভেম্বর).
-   Collection notice (tomorrow ০৪ ডিসেম্বর): পালং শাক 25 কেজি +
    টমেটো 40 কেজি = 65 কেজি.
-   People: buyer মুশফিক হুসেন; farmer রহিম উদ্দিন (সাভার, ঢাকা).
-   Placeholdered decisions — the prototype *shows* a value but the
    product decision is still open (Section 12): multi-farmer cart
    (#7), COD/MFS payment options (#9), flat ৳40 delivery (#17),
    static "closest farmer" distances with no location logic (#4),
    sample ratings (#11), and the absence of registration (#2, #3).

### 16.4 Interaction and state coverage

-   Buyer home: search + category/chip filtering, active states, live
    result count, clear button, empty state ("কোনো সবজি পাওয়া যায়নি").
-   Product: farmer selection re-renders price in three places; qty
    stepper clamped to 1–99.
-   Cart: live recalculation of line totals, subtotal, total and the
    header count; removing all rows swaps to the empty state.
-   Checkout: place-order disabled until the confirmation checkbox.
-   Farmer আজ: ready-checklist counter updates items **and** kg live;
    bulk button checks all; completion message; stepper flips status at
    0 kg.
-   Farmer মজুত: filter chips, stats recompute on every change, status
    flip, empty state.
-   Profile: dialog open/close paths as in 16.1.
-   Loading states are not applicable (static files, no async);
    success/empty/error and validation states exist where noted.

### 16.5 Quality baseline (verified 05 December 2026)

All 10 pages were checked at **390px and 1024px**; keep this baseline
when changing anything:

-   No horizontal page overflow (`scrollWidth == innerWidth`).
-   No text below 12px.
-   Tap targets ≥40px, primary controls ≥44px (except label-wrapped
    inputs and known decorative overhangs).
-   All images load (logo on 10 pages, 14 vegetable references).
-   Buyer topbar reads logo-left / actions-right at both widths;
    farmer sidebar ≥760px, bottom bar below.

### 16.6 Explicitly out of scope for the prototype

Backend, authentication, persistence, real routing/search, agent or
admin tooling, order lifecycle beyond sample display, inventory
reservation, payment or delivery logic, notifications, and a
language switcher.

**Document status:** Working product context plus a prototype snapshot
(Section 16). Update this file as product decisions are confirmed, and
refresh Section 16 whenever the prototype changes.
