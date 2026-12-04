# Golfmate

Golfmate is a small, static website for a golf community. It introduces the
club, presents membership options and golf events, and displays a shop style
catalogue of golf apparel.

## Pages

- **Home** (`index.html`) — introduces Golfmate and links to the main sections.
- **Membership** (`pages/membership.html`) — shows Starter, Pro, and Elite
  plans. The inquiry form uses a `mailto:` action and opens the visitor's email
  application.
- **Championships** (`pages/championships.html`) — lists 2026 events and
  provides a schedule table.
- **Shop** (`pages/shop.html`) — presents products, category jump links, and
  email inquiry links.
- **Site map** (`sitemap.html`) — lists and links to all main pages.

## Technologies

- HTML for page structure and content
- CSS for layout, colors, typography, responsive behavior, and focus styling
- CSS custom properties in `styles/styles.css` for shared design values

The layouts use floats and clamp() for sizing and responsiveness across screen sizes,
The site has no Script build step or package installation
requirement.

## Typography

- **Body text and form controls:** Arial, sans-serif
- **Headings, card titles, prices, and banner statement:** Georgia, serif
- **Body line height:** 1.6 for comfortable reading
- **Heading line height:** 1.2
- **Text hierarchy:** CSS variables define reusable sizes for small labels,
  captions, body text, prices, section headings, and responsive page headings.
- **Fluid type:** Body text and headings use `clamp()` with `rem` minimum and
  maximum values and a fluid `rem` plus `vw` preferred value. This lets text
  scale with the viewport while retaining user zoom support.
- **Labels:** Section labels use uppercase text, bold weight, and increased
  letter spacing.

Typography is managed through custom variables declared at root of the
`styles/styles.css`, including `--body-font`, `--heading-font`,
`--main-heading-size`, and `--section-heading-size`.

## Project layout

```text
GOLFMATE/
├── index.html
├── sitemap.html
├── images/
├── pages/
│   ├── championships.html
│   ├── membership.html
│   └── shop.html
└── styles/
    └── styles.css
```

## Viewing the site

Open `index.html` in a browser. Relative links connect the main pages and
`sitemap.html`; each page loads the shared stylesheet from `styles/styles.css`.

## Assets and contact links

The site's image assets are stored in the `images/` directory. Page markup uses
relative paths to load those files.
Image are obtained from Google and Nike store 



