# Martina Fotografka

Portfolio website of **Martina Hladká**, a Czech wedding, portrait and family photographer.

🌐 **Live site:** [mhfotograf.cz](https://mhfotograf.cz)
📷 **Instagram:** [@martinahladka_fotograf](https://www.instagram.com/martinahladka_fotograf/)

The site is a single-page, Czech-language portfolio that presents Martina's services, pricing and galleries, and makes it easy for visitors to send an enquiry by email.

## Sections

- **Home** – hero image with quick links to wedding and portrait photography
- **O mně** (About me) – short introduction to Martina's approach
- **Svatby** (Weddings) – wedding photography and pricing, with a pre-filled enquiry email
- **Portréty** (Portraits & family) – portrait/family sessions and pricing, with a pre-filled enquiry email
- **Galerie** (Galleries) – full galleries for weddings, portraits & couples, and companies & events
- **Outfit guide** – a "What to wear to a photoshoot?" modal with colour, fabric and styling tips
- **Kontakt** (Contact) – email and Instagram

## Tech stack

A deliberately simple static site with no build step:

- Plain HTML in a single `index.html` with inline CSS and JavaScript
- [Tailwind CSS](https://tailwindcss.com/) loaded via the CDN script
- Self-hosted fonts (Bodoni Moda and Archivo)
- WebP images for fast loading
- SEO basics: meta description, Open Graph tags and `schema.org` structured data (`ProfessionalService`)

## Project structure

```
.
├── index.html      # the whole website
├── CNAME           # custom domain (mhfotograf.cz)
└── upload/         # images
    ├── favicon/    # favicons
    ├── full-width/ # hero images (desktop and mobile)
    ├── full_height/, full-height-second/  # full-height gallery images
    ├── svatby/     # wedding images
    ├── fotograf/   # portrait of the photographer
    └── modal/      # images for the outfit guide
```

## Running locally

No installation needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deployment

The repository includes a `CNAME` file for the custom domain `mhfotograf.cz`, so it is set up to be served as a static site (e.g. GitHub Pages). Changes to the default branch go live once the hosting build finishes.

## Editing content

- **Text, prices and links** – edit `index.html` directly.
- **Photos** – add optimised `.webp` files under `upload/` and reference them in `index.html`.
- **Contact details** – the email address appears in the footer, the enquiry buttons (`mailto:` links) and the structured data block; update all three together.

## License and image rights

All photographs and text are © Martina Hladká. Please do not reuse them without permission.
