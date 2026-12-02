# EkLink landing page

EkLink is a responsive, static landing page for a digital business card and networking product. The page follows the supplied Figma direction with a warm paper palette, Bricolage Grotesque display type, DM Sans body copy, lavender CTAs, rounded editorial cards, product mockups, and smooth section navigation.

The implementation is intentionally rendered in the repository instead of depending on a cross-origin Figma iframe. That keeps the page reliable in production, prevents fixed-canvas clipping, and makes the layout responsive on small screens.

## Run locally

No build step is required. Serve the repository root with any static server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Included interactions

The header becomes sticky with a compact mobile menu, internal links use smooth scrolling, section navigation updates as you move through the page, reveal animations respect reduced-motion preferences, and FAQ rows expand inline. All page actions stay within the landing page; there are no external redirects or new-tab links.

## Source reference

[EkLink Figma design frame](https://www.figma.com/design/p6EcLOzUJ0t07zSLQtI5Mr/EkLink?node-id=1-1973&t=Vga2wyLd86I3fkFD-1) · [EkLink Figma prototype](https://www.figma.com/proto/p6EcLOzUJ0t07zSLQtI5Mr/EkLink?node-id=2-369&t=BaULYBwn34sWMmzJ-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2%3A1496)
