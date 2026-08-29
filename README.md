# Scoop & Swirl Ice Cream Parlour — Website

A fully functional, responsive business website for **Scoop & Swirl**, a premium ice cream parlour in Coimbatore, Tamil Nadu. Built as a college web development project using only **HTML5, CSS3 and vanilla JavaScript** — no frameworks, no build tools.

🔗 Open `index.html` in any modern browser to run the site (no server required).

---

## Project Description

Scoop & Swirl's website is designed to look and feel like a real commercial food-brand landing page: a cinematic hero section, a full flavour menu with a working cart, promotions, testimonials, a photo gallery with lightbox, and a contact/location section — all wrapped in a warm, premium "cream, chocolate & berry" visual identity.

**Tagline:** *Happiness Served One Scoop at a Time*
**Location:** RS Puram, Coimbatore, Tamil Nadu, India

---

## Technologies Used

- **HTML5** — semantic markup, structured data (JSON-LD), accessible forms
- **CSS3** — custom properties (design tokens), CSS Grid & Flexbox, animations, responsive media queries — no Bootstrap/Tailwind
- **Vanilla JavaScript (ES6+)** — no libraries or frameworks
- **Google Fonts** — Fraunces (display), Plus Jakarta Sans (body), DM Mono (utility/prices)
- **Unsplash** — royalty-free, high-resolution food photography (linked directly from Unsplash's CDN)

---

## Features

### Design
- Custom "drip edge" SVG section dividers that echo melting ice cream
- Cinematic hero with slow image zoom, floating garnish icons and fade-in text
- Warm, restrained colour palette: cream vanilla, chocolate brown, berry pink, caramel
- Fully responsive from 1920px down to 375px — no horizontal scroll at any breakpoint
- Scroll-reveal animations, hover micro-interactions, accessible focus states

### Functionality
- Sticky, transparent-to-solid navigation bar with a working mobile hamburger menu
- Active-section highlighting in the nav as you scroll
- **Category filter + live search** across 12 flavours
- **Fully functional shopping cart** (add / remove / increase / decrease / clear / total), persisted in `localStorage` so it survives a page refresh
- Quantity steppers on both product cards and the cart drawer
- Gallery **lightbox** with keyboard (Esc / ←/→) and button navigation
- **Contact form** with real-time validation and friendly success/error messages (no page reload)
- **Newsletter form** with email validation and confirmation message
- Toast notifications for cart, offers and form actions
- Scroll-to-top button
- Embedded Google Map for the parlour location

### Digital Marketing Principles
- Clear, action-oriented CTAs throughout: *Explore Flavours, Order Now, Grab the Deal, Visit Us Today, Get Directions*
- Visible promotions: Friday 2-for-1 deal, Family Sundae, Student discount
- Social proof: customer ratings, review count, testimonials
- Local SEO phrasing worked naturally into copy: "ice cream parlour in Coimbatore," "fresh ice cream in Coimbatore"

### SEO Implementation
- Descriptive `<title>` and meta description tuned for local search
- Semantic HTML5 (`header`, `nav`, `main`, `section`, `footer`)
- One `<h1>` in the hero, logical `<h2>`/`<h3>` hierarchy throughout
- Descriptive `alt` text on every image
- `IceCreamShop` **LocalBusiness JSON-LD structured data** (address, hours, geo, price range)
- Open Graph tags for social sharing
- Internal anchor links across all sections

---

## Folder Structure

```
Scoop-and-Swirl/
│
├── index.html
├── README.md
│
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

Product, gallery and review images are loaded directly from Unsplash's CDN (royalty-free, no attribution required) so the project stays lightweight and the photography stays high-resolution on every device.

---

## How to Run

1. Unzip the project folder.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) — double-click works, no server needed.
3. To edit styles, open `css/style.css`. To edit behaviour, open `js/script.js`.

No installation, build step, or internet-dependent tooling is required beyond loading the Google Fonts and Unsplash images, both of which work over a normal internet connection.

---

## Accessibility Notes

- Semantic landmarks (`header`, `nav`, `main`, `footer`, `aside`)
- Labelled form fields with visible error messages
- Visible keyboard focus states on all interactive elements
- ARIA labels on icon-only buttons (cart, menu toggle, lightbox controls)
- Sufficient colour contrast on text over both light and dark backgrounds
- `prefers-reduced-motion` respected — animations are minimised for users who request it
