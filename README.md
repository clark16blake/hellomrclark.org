# Clark Educational Consulting website

A simple static website (HTML + CSS, no build step) for Blake Clark.

## Files
- `index.html` – all page content (consulting, book, reviews, about, contact)
- `styles.css` – colors, fonts and layout (colors are at the top under `:root`)
- `images/` – photos and the book cover
- `favicon.svg` – the little hexagon icon in the browser tab
- `_headers` – caching rules for Cloudflare

## Put it on GitHub (no coding tools needed)
1. Sign in at github.com and click **New repository**. Name it something like `clark-educational-consulting`, then **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. Drag in everything from this folder (`index.html`, `styles.css`, `favicon.svg`, `_headers`, `README.md`, and the whole `images` folder). Click **Commit changes**.

## Publish with Cloudflare Pages
1. Sign in at dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Authorize GitHub and choose the repository.
3. Build settings: Framework preset **None**, Build command **(leave blank)**, Build output directory **/**.
4. Click **Save and Deploy**. You'll get a free `something.pages.dev` address in about a minute.
5. To use your own domain (e.g. clarkeducationalconsulting.com): open the project → **Custom domains** → **Set up a custom domain**.

Every time you change a file on GitHub, Cloudflare republishes the site automatically.

## Common edits
- **Add a review:** in `index.html`, find `BOOK REVIEWS` or `PD REVIEWS`, copy one `<figure class="quote ...">…</figure>` block, paste it below, and change the words.
- **Add a photo:** upload the image into `images/`, then in `index.html` find `PHOTO BAND` and add a line like
  `<img src="images/your-photo.jpg" alt="Short description of the photo">`
- **Change contact info:** search `index.html` for `contact-card`.
