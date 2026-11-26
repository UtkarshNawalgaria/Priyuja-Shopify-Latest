# Priyuja Shopify

Theme for priyuja.com. The `main` branch is connected to the live Shopify theme, so work on a branch and preview it as an unpublished theme before merging.

## How the theme is built

Brand pages (home, fabric pages, store pages, saree types) are made only from the reusable `priyuja-*` sections and use the lean `priyuja` layout. Blog, cart, account and policy pages still use the base Impulse theme through `theme.liquid`, with the brand colours and fonts applied on top.

- `assets/priyuja-system.css` holds everything visual: colour and type tokens, base styles for every page, and the CSS for every `priyuja-*` component. Sections carry no CSS of their own.
- `layout/priyuja.liquid` loads only the Priyuja stylesheet. A template opts in with `"layout": "priyuja"`.
- `snippets/priyuja-tracking.liquid` holds Google Ads, the WhatsApp conversion, gclid stamping and Clarity for both layouts.

### Brand

Cream ground `#F6F1E7`, warm ink `#1C1209`, one sindoor accent `#A91C0C` from the logo, maroon `#4E1020` only for the closing band, zari gold `#B8892E` only as a 1px rule. Cormorant Garamond for headings at weight 500, DM Sans for everything else. No italics, no capitalised labels, no emoji. The numbered shade tab (`.pj-tab`) marks weave numbers, step numbers and colours only.

### Sections

| Section | Use it for | Content from |
|---|---|---|
| Header, Footer | Site-wide, in the header and footer groups | Settings, Shopify menus |
| Announcement | Thin maroon bar at the top of a page | Settings |
| Breadcrumb | Path above a page title, with BreadcrumbList data | Settings, page title |
| Hero | Page opening: label, heading, text, two buttons, photo | Settings, or the page's fabric entry |
| Facts | A row of figures or a spec panel | Blocks, or the fabric's quick facts |
| Media and text | Photo beside text, with optional points and a link | Settings, fabric "about", or the fabric store note |
| Rich text | Longer text, optionally in columns | Settings, fabric "how it's made", or styling and care |
| Steps | Numbered process | Blocks |
| Features | A grid of short items | Blocks, or the fabric's types |
| Cards | Photo cards or a link list | Blocks, the fabric gallery, or every fabric page |
| Terms | Business terms as columns or single cells | Blocks |
| Quotes | Testimonials | Blocks |
| FAQ | Questions with FAQPage data | Blocks, or the fabric's FAQs |
| Stores | Store cards with Store data, plus info panels | Blocks |
| Shade card | Custom colours as numbered thread tassels | Blocks |
| Closing band | Maroon call to action with contact details | Settings, blocks |
| WhatsApp float | Fixed chat button | Settings |

Every content section has the same style settings: background (cream, raised cream, white, maroon band), spacing and an optional anchor id. Headings accept `[fabric]`, which becomes the fabric name on fabric pages.

Fabric pages read from the `fabric` metaobject linked through the page metafield `custom.fabric`. The per-page note about the Varanasi store lives in `snippets/priyuja-fabric-store-note.liquid` until it moves into a metaobject field.
