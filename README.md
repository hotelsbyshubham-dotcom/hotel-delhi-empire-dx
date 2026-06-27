# Hotel Delhi Empire DX — Website

A fully responsive, SEO-optimized 5-page static website for **Hotel Delhi Empire DX**, a 3-star hotel in Paharganj, New Delhi.

## Project Structure

```
hotel-delhi-empire-dx/
├── index.html          # Home page
├── about.html          # About Us
├── rooms.html          # Rooms & Services
├── gallery.html        # Photo Gallery (masonry + filter + lightbox)
├── contact.html        # Contact form, map, info
├── sitemap.xml         # SEO sitemap
├── robots.txt          # Crawler directives
├── css/
│   └── styles.css      # Global stylesheet (mobile-first, responsive)
├── js/
│   └── main.js         # Sticky nav, mobile menu, gallery filter, lightbox, form
├── images/             # Place your real GBP photos here
└── README.md
```

## Tech

- **Pure HTML5 + CSS3 + vanilla JS** — no frameworks, no build step. Open `index.html` in any browser.
- Loads Google Fonts (Inter + Playfair Display) over CDN.
- Embeds Google Maps via an `<iframe>` query embed (no API key required).
- Images currently use **Unsplash** placeholders — see "Replacing photos" below.

## Key Features

- **Sticky header** with logo, primary navigation, prominent green **Call Now** and **WhatsApp** CTAs.
- **Floating phone & WhatsApp buttons** on mobile (auto-hidden on desktop).
- **5 pages** with consistent shared header/footer and shared CSS/JS.
- **Responsive design** — mobile-first, tested at 360px, 768px, 1024px, 1440px.
- **Strict semantic HTML** — `<header>`, `<main>`, `<footer>`, `<nav>`, `<section>`, `<article>`, with H1 → H2 → H3 hierarchy.
- **SEO meta tags** per page: unique `<title>`, meta description, canonical, Open Graph, Twitter Card.
- **JSON-LD structured data** on every page — `Hotel` + `LocalBusiness` schema with:
  - Business name, full address, geo coordinates (28.6448, 77.2127)
  - Star rating (3), aggregate rating
  - Telephone (+91-89206-61188), email (gm@hoteldelhiempiredx.in), URL
  - Amenity features, check-in/out times, room count
  - Page-specific schema: `AboutPage`, `ContactPage`, `ImageGallery`, `BreadcrumbList`, `HotelRoom`
- **Descriptive alt tags** on every image for image SEO.
- **Functional contact form** that validates inputs and opens the user's mail client pre-filled (easy to swap for a backend endpoint — see `js/main.js`, `initContactForm`).
- **Google Maps embed** in footer (every page) and a larger embed on the Contact page.
- **Gallery** with category filters (All / Exterior / Rooms / Lobby / Dining / Bathrooms) and click-to-open lightbox.
- `sitemap.xml` and `robots.txt` ready for deployment.

## Hotel Information Embedded

- **Name:** Hotel Delhi Empire DX
- **Address:** 8678, Arakashan Road, Arya Nagar, Paharganj, New Delhi, Delhi 110055, India
- **Phone:** +91 89206 61188 → `tel:+918920661188`
- **WhatsApp:** `https://wa.me/918920661188`
- **Email:** gm@hoteldelhiempiredx.in
- **Star Rating:** 3-star
- **Geo:** 28.6448° N, 77.2127° E
- **Rooms:** 30 (Standard, Deluxe, Family)
- **Amenities:** AC, Free Wi-Fi, 24-hr front desk, Room service, Free parking, Laundry, Conference room, Tour desk, Airport transfer

## Replacing Photos with Your Real GBP Images

Because the Google share link (`https://share.google/ULslC9m2ND4RhTzOk`) blocks programmatic access, this site currently uses high-quality **Unsplash** stock photos as placeholders. To replace them:

1. **Download** each photo from your Google Business Profile (right-click → Save image).
2. **Save them** into the `images/` folder using descriptive names, e.g.:
   - `images/exterior-front.jpg`
   - `images/lobby-main.jpg`
   - `images/room-standard-1.jpg`
   - `images/room-deluxe-1.jpg`
   - `images/bathroom-1.jpg`
   - `images/dining-breakfast.jpg`
3. **Search & replace** the Unsplash URLs in each HTML file. For example, replace:
   ```html
   <img src="https://images.unsplash.com/photo-1566073771259-6a8506099945?w=900&q=80" alt="..." />
   ```
   with:
   ```html
   <img src="images/lobby-main.jpg" alt="..." />
   ```
4. Update the `og:image` URLs in each page's `<head>` to point to your real images (use absolute URLs after deployment).
5. Update the JSON-LD `image` array in each page's structured data block likewise.
6. **Keep the descriptive `alt` text** — it's already SEO-tuned for image search.

> Tip: aim for ~1200px wide JPGs at ~80% quality for a good balance of clarity and load speed.

## Connecting the Contact Form to a Backend

The form currently opens the user's email client (mailto: gm@hoteldelhiempiredx.in). To accept submissions server-side:

Open `js/main.js`, find `initContactForm()`, and replace the `mailto:` block with a `fetch()` call to your endpoint, for example:

```js
fetch("https://formspree.io/f/your-form-id", {
  method: "POST",
  headers: { "Content-Type": "application/json", "Accept": "application/json" },
  body: JSON.stringify({ name, email, phone, message })
})
.then(res => res.ok ? showStatus(status, "Thanks! We'll be in touch within 24 hours.", "success")
                    : showStatus(status, "Sorry, something went wrong. Please call us.", "error"));
```

Popular no-code form backends: Formspree, Getform, Web3Forms, Netlify Forms, FormSubmit.

## Deployment

This is a fully static site — deploy anywhere:

- **Netlify / Vercel / Cloudflare Pages:** drag-and-drop the folder.
- **GitHub Pages:** push the folder to a repo and enable Pages.
- **Traditional hosting (cPanel / FTP):** upload the entire folder to `public_html/`.

After deployment:
1. Set up an SSL certificate (free via Let's Encrypt on most hosts).
2. Submit `sitemap.xml` to [Google Search Console](https://search.google.com/search-console).
3. Verify your business at [Google Business Profile](https://business.google.com) and link the website.
4. Update `https://www.hoteldelhiempiredx.in/` in canonical and OG URLs if your final domain differs.

## Browser Support

Modern browsers — Chrome, Edge, Firefox, Safari (last 2 versions), plus iOS Safari and Chrome Android.

## License

All HTML/CSS/JS code is provided for the exclusive use of Hotel Delhi Empire DX.
Stock photos by [Unsplash](https://unsplash.com) are used as placeholders under the Unsplash License — replace before going to production with your own GBP photos.
