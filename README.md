# mindreeder.com

The website of Craig Reeder, mentalist: <https://mindreeder.com>

## Content

Page text is in `content/`, lists and short labels are in `data/`, and site settings are in `hugo.toml`. Form fields and some headings are in `layouts/`.

### Pages

| File | Changes | Example |
|---|---|---|
| `content/_index.md` | Home: description, section headings, intro text | `intro_heading: "An evening of mindreading"` |
| `content/about.md` | About: biography, philosophy heading, portrait | `portrait: "images/portrait.jpg"` |
| `content/contact.md` | Contact: heading, intro text, reply note | `reply_note: "Replies are typically sent within 48 hours."` |
| `content/shows/_index.md` | Shows list: title and subtitle | `title: "Shows"` |
| `content/shows/<name>.md` | One show. `weight` sets the order, and the home page shows the first three | See below |
| `content/chunks/cta-availability.md` | Booking call at the end of the home page | `heading_em: "unforgettable?"` |
| `content/chunks/bespoke-body.md` | Custom-show text on the Shows page | `heading: "Don't see what you're looking for?"` |
| `content/chunks/lead-time.md` | Booking lead time on the Contact page | `title: "Booking Lead Time"` |
| `content/journal/_index.md` | Journal title and subtitle. Not published. See [Journal](#journal) | `title: "The Journal"` |

A show:

```markdown
---
title: "Parlour Shows"
description: "Structured mentalism performances with a narrative arc"
background: "/images/backgrounds/parlour-shows.svg"
duration: "15 – 75 minutes"
audience_size: "10 – 60"
weight: 3
---

## The Parlour Show

Text of the show page.
```

### Journal

The journal is off. To turn it on:

1. Remove the `build` block from `content/journal/_index.md`.
2. Uncomment the Journal entry under `[menu]` in `hugo.toml`.
3. Add posts as `content/journal/<name>.md`.

```markdown
---
title: "Post title"
date: 2027-01-15
description: "One line for the journal list"
---

Text of the post.
```

### Data

| File | Changes |
|---|---|
| `data/site.yaml` | Name, hero line, header and footer text |
| `data/ui.yaml` | Button and link labels |
| `data/philosophy.yaml` | Philosophy cards |
| `data/testimonials.yaml` | Testimonials. If the list has entries, they replace the philosophy cards on the home page |
| `data/social.yaml` | Footer social links. `name` matches an SVG file in `assets/icons/` |

```yaml
# data/site.yaml
hero_line: "Extraordinary experiences that stay with you"
# Words the home page forms before "Mind". Each has four letters.
reveal_guesses: [Card, Aura, Palm]
```

```yaml
# data/ui.yaml
cta_book: "Book Craig"
```

```yaml
# data/philosophy.yaml
items:
  - title: "Human Connection"
    background: "/images/backgrounds/human-connection.svg"
    body: "The connection between performer and audience matters more than any single effect."
```

```yaml
# data/testimonials.yaml
items:
  - quote: "Your testimonial text here."
    name: "Full Name"
    role: "Title or Event"
```

To add an icon, save its SVG from [Simple Icons](https://simpleicons.org/) as `assets/icons/<name>.svg`. A missing file leaves the link empty.

```yaml
# data/social.yaml
items:
  - name: "instagram"
    url: "https://instagram.com/craigmindreeder"
```

### Settings and files

| File or folder | Changes | Example |
|---|---|---|
| `hugo.toml` | Menus, site description, email, Formspree form ID | `email = "contact@mindreeder.com"` |
| `static/images/` | Portrait and card background art | `static/images/portrait.jpg` |
| `static/favicon.svg` | Browser tab icon | `static/favicon.svg` |
| `design/og-preview.html` | Source of the link preview image, `static/og-image.png`. It has its own copy of the text | `<p class="line">Extraordinary experiences that stay with you</p>` |

After a change to `design/og-preview.html`, run `task og-image`.

## Commands

Required tools:

- [Hugo](https://gohugo.io/) 0.158 or later
- Node.js and npm
- [Task](https://taskfile.dev/)
- For `task og-image` only: `playwright-cli` and `python3`

| Command | Does |
|---|---|
| `task setup` | Install the npm packages |
| `task dev` | Start the dev server |
| `task build` | Build into `public/` |
| `task og-image` | Regenerate the link preview image |

## Deploy

A push to `main` deploys the site. Cloudflare Pages runs `hugo --minify` and publishes `public/`. The `web-infra` repository manages the Cloudflare project.
