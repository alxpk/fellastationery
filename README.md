# FELLA Stationery — Online Stationery & Book Store

A responsive front-end e-commerce website for **FELLA**, a stationery and bookstore storefront built with vanilla HTML, CSS, and JavaScript. The site showcases featured stationery products and books with interactive carousels, a working client-side shopping cart (priced in Malaysian Ringgit, **RM**), a sign-in modal, customer reviews, and a mobile-friendly bottom navigation bar.

---

## Screenshots

### Home & Hero Banner
Promotional hero section featuring the top search bar, sticky navigation bar, and an auto-playing book slider displayed on a shelf.

![Home Section](screenshots/home.png)

### Featured Products Carousel
Interactive product slider displaying stationery items with discounted pricing in RM and working **Add to Cart** buttons.

![Featured Products](screenshots/featured.png)

### Newsletter & New Arrivals (`#What's New`)
Email subscription banner followed by an auto-playing carousel of newly arrived stationery items.

![Newsletter and New Arrivals](screenshots/newsletter-arrivals.png)

### Client Reviews
Customer testimonial cards featuring reviewer profiles and 5-star ratings.

![Client Reviews](screenshots/reviews.png)

### About Us & Footer
Brand story for FELLA, community highlights, customer service links, contact info, and social links.

![About Us and Footer](screenshots/about-footer.png)

---

## Features

- **Responsive Navigation**: Top header with logo, search bar, favorites/cart/login icons, sticky section navbar on scroll, and a fixed bottom icon bar on mobile screens (`<= 768px`).
- **Interactive Product Carousels**: Touch-friendly, auto-playing [Swiper.js](https://swiperjs.com/) sliders for the hero book shelf, featured stationery catalog (10 products), and new arrivals.
- **Working Shopping Cart**: Slide-out cart drawer that lets users add products, automatically increment quantities, remove items, view the live RM total, and trigger a purchase confirmation.
- **Sign-In Modal**: Slide-in authentication overlay with email, password, and "Remember me" fields.
- **Store Highlights**: Dedicated service banner showcasing Free Shipping (orders over RM60), Secure Payment, 7-Day Easy Returns, and 24/7 Support.
- **Newsletter, Reviews & Brand Story**: Email subscription section, client testimonials, and an "About FELLA" section detailing the store's story, community workshops, and mission.

---

## Tech Stack

- **HTML5** — Semantic single-page storefront structure (`web.html`)
- **CSS3** — Custom properties (pastel lavender theme), Flexbox/Grid layouts, and responsive media queries (`style.css`)
- **Vanilla JavaScript** — Cart management, modal/drawer toggles, sticky navbar behavior, and slider setup (`script.js`)
- **[Swiper 7](https://swiperjs.com/)** (CDN) — Responsive product and book carousels
- **[Font Awesome 5](https://fontawesome.com/)** (CDN) — UI, star rating, and social icons
- **[Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)** — Typography

---

## Project Structure

```text
fellastationery/
├── web.html          # Main storefront page (sections, modals, shopping cart)
├── style.css         # Theme styling, layout rules, and responsive breakpoints
├── script.js         # Interactive UI controls, Swiper sliders, and cart logic
├── png/              # Product photos, book covers, avatars, and textures
├── screenshots/      # Preview screenshots embedded in this README
└── README.md         # Project documentation
```

---

## Getting Started (Run Locally)

Because image paths in `web.html` reference `/png/...` from the site root, serve the project using a local web server from the repository root rather than opening the file directly via `file://`.

### Option 1: Python (Recommended)

```bash
python -m http.server 8000
```

Then open **http://localhost:8000/web.html** in your browser.

### Option 2: VS Code Live Server

1. Open this folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `web.html` and choose **Open with Live Server**.

### Option 3: Node.js (`serve`)

```bash
npx serve .
```

Then open the local URL printed in the terminal and navigate to `/web.html`.

---

## Credits

Created by **Fell Sdn Bhd**.
