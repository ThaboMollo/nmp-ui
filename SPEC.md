# Ntsako Mzayiya Physiotherapy - EleventyJS Build Spec

> Single-page landing site for a home-based physiotherapy business.
> Priority: **Responsiveness** and **SEO**.

---

## 1. Project Structure

```
nmp/
├── .eleventy.js              # Eleventy config
├── package.json
├── src/
│   ├── _data/
│   │   ├── site.json         # Global site metadata (SEO, contact, social)
│   │   └── services.json     # Services array (drives card rendering)
│   ├── _includes/
│   │   ├── layouts/
│   │   │   └── base.njk      # HTML shell (head, body, scripts)
│   │   ├── partials/
│   │   │   ├── nav.njk
│   │   │   ├── hero.njk
│   │   │   ├── services.njk
│   │   │   ├── values.njk
│   │   │   └── footer.njk
│   │   └── components/
│   │       ├── service-card.njk
│   │       ├── value-pillar.njk
│   │       └── bento-tile.njk
│   ├── assets/
│   │   ├── css/
│   │   │   └── styles.css    # Single CSS file (custom properties + utility classes)
│   │   ├── fonts/            # Self-hosted Inter + Playfair Display (WOFF2)
│   │   └── icons/            # Lucide SVG sprite or inline SVGs
│   └── index.njk             # Landing page (composes partials)
└── dist/                     # Build output
```

---

## 2. Technology Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Eleventy | ^3.0 | Static site generator |
| Nunjucks | (built-in) | Templating |
| PostCSS + Autoprefixer | latest | CSS processing, vendor prefixes |
| cssnano | latest | CSS minification (production) |
| eleventy-plugin-seo | latest | Meta tag generation |
| @11ty/eleventy-img | latest | Image optimisation (if images added later) |

### package.json scripts

```json
{
  "scripts": {
    "dev": "eleventy --serve --watch",
    "build": "eleventy",
    "build:prod": "NODE_ENV=production eleventy"
  }
}
```

---

## 3. Data Architecture

### `src/_data/site.json`

```json
{
  "name": "Ntsako Mzayiya Physiotherapy",
  "physiotherapist": "Lindokuhle Mzayiya",
  "title": "Physiotherapist",
  "tagline": "Moving You Towards Better Health",
  "description": "Professional care, personalised recovery, and better health — delivered to your home by Lindokuhle Mzayiya, Physiotherapist.",
  "url": "https://ntsakophysio.co.za",
  "locale": "en_ZA",
  "contact": {
    "phone": "072 881 3789",
    "phoneTel": "+27728813789",
    "email": "kuhlemzayiya@gmail.com"
  },
  "location": {
    "type": "Home Based Therapy",
    "description": "Professional physiotherapy delivered to the comfort of your home",
    "areaServed": "South Africa"
  },
  "nav": [
    { "label": "Services", "href": "#services" },
    { "label": "About", "href": "#about" },
    { "label": "Contact", "href": "#contact" }
  ],
  "cta": {
    "label": "Book a Session",
    "href": "#contact"
  },
  "values": [
    {
      "icon": "house",
      "title": "Convenient",
      "description": "No travel, no waiting rooms. Professional physiotherapy delivered to your home on your schedule."
    },
    {
      "icon": "heart-handshake",
      "title": "Compassionate",
      "description": "Every treatment plan is built with empathy, patience, and genuine care for your wellbeing and recovery journey."
    },
    {
      "icon": "crosshair",
      "title": "Focused on You",
      "description": "One-on-one sessions designed entirely around your goals, your pace, and your path to recovery."
    }
  ]
}
```

### `src/_data/services.json`

```json
[
  {
    "icon": "activity",
    "title": "Sports Injury Rehabilitation",
    "description": "Expert treatment for athletic injuries, helping you return to peak performance safely and efficiently."
  },
  {
    "icon": "brain",
    "title": "Neurological Rehabilitation",
    "description": "Specialised care for neurological conditions, restoring movement and independence through targeted therapy."
  },
  {
    "icon": "wind",
    "title": "Respiratory Rehabilitation",
    "description": "Breathing exercises and chest physiotherapy to improve lung function and respiratory health."
  },
  {
    "icon": "baby",
    "title": "Paediatric Rehabilitation",
    "description": "Gentle, age-appropriate therapy for children to support development and recovery from injuries or conditions."
  },
  {
    "icon": "heart-pulse",
    "title": "Geriatric Rehabilitation",
    "description": "Compassionate care for elderly patients, improving mobility, balance, and quality of life in the comfort of home."
  },
  {
    "icon": "shield-check",
    "title": "Pain Management",
    "description": "Evidence-based pain relief strategies combining manual therapy, exercise, and education for lasting results."
  }
]
```

---

## 4. SEO Strategy

### 4A. HTML Semantics

Every section uses semantic landmarks for crawlers and screen readers:

```html
<header>         <!-- nav.njk -->
<main>
  <section id="hero">       <!-- hero.njk -->
  <section id="services">   <!-- services.njk -->
  <section id="about">      <!-- values.njk -->
</main>
<footer id="contact">       <!-- footer.njk -->
```

### 4B. Meta Tags (`base.njk <head>`)

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{ site.name }} — {{ site.tagline }}</title>
<meta name="description" content="{{ site.description }}">
<meta name="theme-color" content="#0D2137">

<!-- Open Graph -->
<meta property="og:title" content="{{ site.name }} — {{ site.tagline }}">
<meta property="og:description" content="{{ site.description }}">
<meta property="og:type" content="website">
<meta property="og:url" content="{{ site.url }}">
<meta property="og:locale" content="{{ site.locale }}">

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="{{ site.name }}">
<meta name="twitter:description" content="{{ site.description }}">

<!-- Canonical -->
<link rel="canonical" href="{{ site.url }}">
```

### 4C. Structured Data (JSON-LD)

Inject into `base.njk` before `</head>`:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HealthBusiness",
  "name": "{{ site.name }}",
  "description": "{{ site.description }}",
  "url": "{{ site.url }}",
  "telephone": "{{ site.contact.phoneTel }}",
  "email": "{{ site.contact.email }}",
  "priceRange": "$$",
  "areaServed": "{{ site.location.areaServed }}",
  "serviceType": "Physiotherapy",
  "employee": {
    "@type": "Person",
    "name": "{{ site.physiotherapist }}",
    "jobTitle": "{{ site.title }}"
  },
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Physiotherapy Services",
    "itemListElement": [
      {% for service in services %}
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "{{ service.title }}",
          "description": "{{ service.description }}"
        }
      }{% if not loop.last %},{% endif %}
      {% endfor %}
    ]
  }
}
</script>
```

### 4D. Performance Budget (Core Web Vitals Targets)

| Metric | Target | How |
|--------|--------|-----|
| LCP | < 1.5s | Self-hosted fonts, no JS framework, inline critical CSS |
| FID/INP | < 100ms | Zero client-side JS (except mobile nav toggle) |
| CLS | 0 | Explicit font-display: swap, reserved image dimensions |
| Total page weight | < 100KB | Static HTML, minified CSS, WOFF2 fonts, SVG icons |

### 4E. Additional SEO

- `robots.txt` at root allowing all crawlers
- `sitemap.xml` generated via `@11ty/eleventy-plugin-sitemap`
- `<html lang="en-ZA">` for locale signal
- All images (if added) get descriptive `alt` text
- Heading hierarchy: single `<h1>` in hero, `<h2>` per section, `<h3>` per card

---

## 5. Design Tokens (CSS Custom Properties)

Extracted from the Pencil design. Defined in `:root` in `styles.css`:

```css
:root {
  /* === Surfaces === */
  --surface-primary: #F5F5F5;
  --surface-secondary: #E0F2F1;
  --surface-inverse: #0D2137;

  /* === Foreground === */
  --fg-primary: #0D2137;
  --fg-secondary: #37474F;
  --fg-muted: #78909C;
  --fg-inverse: #FFFFFF;
  --fg-soft: #B0BEC5;
  --fg-faint: #546E7A;

  /* === Accent === */
  --accent: #00897B;
  --accent-dark: #00695C;
  --accent-light: #B2DFDB;

  /* === Translucent === */
  --white-10: rgba(255, 255, 255, 0.06);
  --white-divider: rgba(255, 255, 255, 0.10);

  /* === Typography === */
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-body: 'Inter', system-ui, sans-serif;
  --font-mono: 'Geist Mono', monospace;

  /* === Spacing (8px grid) === */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 80px;

  /* === Radii === */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-full: 9999px;
}
```

---

## 6. Responsive Strategy

### Breakpoints (mobile-first)

```css
/* Base: 0–639px (mobile, single column) */
/* sm:   640px+  (large phones, landscape) */
/* md:   768px+  (tablets) */
/* lg:   1024px+ (small desktop) */
/* xl:   1440px+ (design spec width) */
```

### Section-by-Section Responsive Behaviour

#### Navigation
| Breakpoint | Behaviour |
|---|---|
| Mobile (< 768px) | Logo left, hamburger icon right. Nav links in a slide-down panel. CTA button full-width in panel. |
| Desktop (768px+) | Logo left, inline nav links + CTA button right. Horizontal layout, `justify-content: space-between`. |

#### Hero
| Breakpoint | Behaviour |
|---|---|
| Mobile | Padding: 20px sides, 40px top. Headline: 32px. Subtext: 16px. Bento tiles stack vertically (1 column), full width. |
| Tablet (768px) | Padding: 40px. Headline: 44px. Bento tiles: 2-column (contact + home tile), CTA full-width below. |
| Desktop (1024px+) | Padding: 64px sides, 48px top. Headline: 56px. Bento tiles: 3 columns, equal width. |

#### Services Grid
| Breakpoint | Behaviour |
|---|---|
| Mobile | 1 column, cards stack vertically, 16px gap. Section padding: 48px 20px. Title: 28px. |
| Tablet (768px) | 2 columns, 20px gap. Title: 34px. Section padding: 60px 40px. |
| Desktop (1024px+) | 3 columns, 24px gap. Title: 40px. Section padding: 80px 120px. |

#### Value Proposition
| Breakpoint | Behaviour |
|---|---|
| Mobile | 1 column pillar cards, stacked. Title: 26px. Section padding: 48px 20px. |
| Tablet (768px) | 3 columns, smaller padding. Title: 30px. |
| Desktop (1024px+) | 3 columns, 24px gap. Title: 36px. Section padding: 80px 120px. |

#### Footer
| Breakpoint | Behaviour |
|---|---|
| Mobile | All content stacks vertically, center-aligned. Business name, tagline, phone, email each on own line. |
| Desktop (768px+) | Two-column: name+tagline left, phone+email right. `justify-content: space-between`. |

---

## 7. Section Specs (Template ↔ Design Mapping)

### 7A. Navigation (`nav.njk`)

```
Tag:      <header>
Layout:   Flex row, space-between, align-center
BG:       transparent (overlays hero)
Padding:  48px 64px → mobile: 20px
```

| Element | Tag | Font | Size | Color | Notes |
|---------|-----|------|------|-------|-------|
| Brand name | `<a>` → `<h1>` visually hidden alt | Playfair Display 600 | 20px → 14px mobile | --fg-inverse | Links to top |
| Nav links | `<nav><ul><li><a>` | Inter 400 | 15px | --fg-inverse @ 0.8 opacity | Smooth scroll to sections |
| CTA button | `<a>` | Inter 600 | 14px | --fg-inverse on --accent bg | border-radius: var(--radius-full); padding: 10px 24px |

**Mobile nav:** JS toggle for hamburger menu. Minimal script (~15 lines):

```js
const toggle = document.querySelector('[data-nav-toggle]');
const menu = document.querySelector('[data-nav-menu]');
toggle.addEventListener('click', () => {
  const expanded = toggle.getAttribute('aria-expanded') === 'true';
  toggle.setAttribute('aria-expanded', !expanded);
  menu.hidden = expanded;
});
```

### 7B. Hero (`hero.njk`)

```
Tag:      <section id="hero">
Layout:   Flex column, align-center
BG:       var(--surface-inverse)
Padding:  48px 64px 64px → mobile: 40px 20px
Gap:      48px
```

| Element | Tag | Font | Size | Color | Notes |
|---------|-----|------|------|-------|-------|
| Headline | `<h1>` | Playfair Display 700 | 56px → 32px mobile | --fg-inverse | line-height: 1.15; max-width: 800px; text-align: center |
| Subtext | `<p>` | Inter 400 | 18px → 16px mobile | --fg-inverse @ 0.85 opacity | line-height: 1.6; max-width: 640px; text-align: center |

**Bento tiles row** (`<div class="bento-row">`): Flex row → column on mobile, gap: 16px.

| Tile | BG | Content |
|------|----|---------|
| Contact | --surface-secondary | "Get in Touch" label (Inter 600, 13px, --accent). Phone row: phone icon + "072 881 3789" (Geist Mono 15px). Email row: mail icon + email. `<a href="tel:">` and `<a href="mailto:">` for tap-to-call/email. |
| Home Based | --surface-secondary | House icon (40px, --accent). "Home Based Therapy" (Playfair 600, 22px, --fg-primary). Description text (Inter 400, 14px, --fg-secondary). Center-aligned. |
| CTA | --accent | "Ready to start your recovery journey?" (Playfair 600, 22px, --fg-inverse). White pill button "Book Your Session" + arrow-right icon. |

### 7C. Services (`services.njk`)

```
Tag:      <section id="services">
Layout:   Flex column, align-center
BG:       var(--surface-primary) (inherits from body)
Padding:  80px 120px → mobile: 48px 20px
Gap:      48px
```

**Header block:** Center-aligned, max-width 700px.

| Element | Tag | Font | Size | Color |
|---------|-----|------|------|-------|
| Eyebrow | `<span>` in pill | Inter 600 | 13px | --accent-dark on --accent-light bg, radius-full |
| Title | `<h2>` | Playfair Display 700 | 40px → 28px mobile | --fg-primary |
| Subtitle | `<p>` | Inter 400 | 16px | --fg-secondary, line-height: 1.6 |

**Cards grid:** CSS Grid, `grid-template-columns: repeat(3, 1fr)` → `repeat(2, 1fr)` tablet → `1fr` mobile.

Each card (rendered via `service-card.njk` macro, data-driven from `services.json`):

```
Tag:      <article>
BG:       var(--surface-secondary)
Radius:   var(--radius-lg) = 16px
Padding:  32px
Gap:      16px (flex column)
```

| Element | Tag | Font | Size | Color |
|---------|-----|------|------|-------|
| Icon container | `<div>` | — | 48x48px, radius-md, bg --accent | Icon: 24px Lucide SVG, --fg-inverse |
| Title | `<h3>` | Inter 600 | 18px | --fg-primary |
| Description | `<p>` | Inter 400 | 14px | --fg-secondary, line-height: 1.6 |

### 7D. Value Proposition (`values.njk`)

```
Tag:      <section id="about">
Layout:   Flex column, align-center
BG:       var(--surface-inverse)
Padding:  80px 120px → mobile: 48px 20px
Gap:      48px
```

**Header:** Same pattern as services header but light-on-dark.

| Element | Tag | Font | Size | Color |
|---------|-----|------|------|-------|
| Eyebrow | `<span>` in pill | Inter 600 | 13px | --accent-light on --white-10 bg |
| Title | `<h2>` | Playfair Display 700 | 36px → 26px mobile | --fg-inverse |
| Subtitle | `<p>` | Inter 400 | 16px | --fg-soft, line-height: 1.6 |

**Pillars row:** 3 columns → 1 column mobile. Rendered via `value-pillar.njk`, data from `site.values`.

Each pillar:

```
BG:       var(--white-10) (rgba(255,255,255,0.06))
Radius:   var(--radius-lg) = 16px
Padding:  36px
Gap:      20px (flex column, center-aligned)
```

| Element | Font | Size | Color |
|---------|------|------|-------|
| Icon circle | — | 56px diameter, radius-full, bg --accent | Icon: 28px Lucide SVG, --fg-inverse |
| Title | Playfair Display 700 | 22px | --fg-inverse |
| Description | Inter 400 | 14px | --fg-soft, line-height: 1.6, text-align: center |

### 7E. Footer (`footer.njk`)

```
Tag:      <footer id="contact">
BG:       var(--surface-inverse)
Padding:  40px 120px → mobile: 32px 20px
Gap:      24px (flex column, center-aligned)
```

| Element | Tag | Font | Size | Color |
|---------|-----|------|------|-------|
| Divider | `<hr>` | — | 1px | --white-divider |
| Business name | `<p>` | Playfair Display 700 | 16px | --fg-inverse |
| Tagline | `<p>` | Inter 400 | 13px | --fg-muted |
| Phone | `<a href="tel:">` | Inter 400 | 13px | --fg-soft, with phone icon (--accent, 16px) |
| Email | `<a href="mailto:">` | Inter 400 | 13px | --fg-soft, with mail icon (--accent, 16px) |
| Copyright | `<p>` | Inter 400 | 12px | --fg-faint |

---

## 8. Eleventy Configuration (`.eleventy.js`)

```js
module.exports = function(eleventyConfig) {
  // Passthrough copy
  eleventyConfig.addPassthroughCopy("src/assets/fonts");
  eleventyConfig.addPassthroughCopy("src/assets/icons");
  eleventyConfig.addPassthroughCopy("src/assets/css");

  // Watch targets
  eleventyConfig.addWatchTarget("src/assets/css/");

  return {
    dir: {
      input: "src",
      output: "dist",
      includes: "_includes",
      data: "_data"
    },
    templateFormats: ["njk", "md"],
    htmlTemplateEngine: "njk"
  };
};
```

---

## 9. Icon Strategy

Use **inline SVGs** from Lucide for best performance and SEO:

1. Download only the 10 icons used: `activity`, `brain`, `wind`, `baby`, `heart-pulse`, `shield-check`, `house`, `heart-handshake`, `crosshair`, `phone`, `mail`, `arrow-right`, `menu`, `x`
2. Create a Nunjucks macro:

```njk
{# components/icon.njk #}
{% macro icon(name, size=24, class="") %}
  {% include "icons/" + name + ".svg" %}
{% endmacro %}
```

3. Each SVG file has `width` and `height` attributes set, with `aria-hidden="true"` since they're decorative alongside text labels.

---

## 10. Font Loading Strategy

Self-host for performance (no Google Fonts external requests):

```css
@font-face {
  font-family: 'Playfair Display';
  src: url('/assets/fonts/playfair-display-700.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Inter';
  src: url('/assets/fonts/inter-variable.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
```

Preload critical fonts in `<head>`:

```html
<link rel="preload" href="/assets/fonts/playfair-display-700.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/assets/fonts/inter-variable.woff2" as="font" type="font/woff2" crossorigin>
```

---

## 11. Accessibility Checklist

- [ ] `<html lang="en-ZA">`
- [ ] Single `<h1>` (hero headline), logical heading hierarchy
- [ ] All interactive elements are keyboard accessible
- [ ] Mobile nav: `aria-expanded`, `aria-controls`, focus trap
- [ ] Phone/email links use `tel:` and `mailto:` protocols
- [ ] Icon-only elements have `aria-hidden="true"` (decorative) or `aria-label` (functional)
- [ ] Colour contrast meets WCAG AA (navy #0D2137 on white = 16.5:1, teal #00897B on white = 4.6:1)
- [ ] Focus-visible styles on all interactive elements
- [ ] Skip-to-content link as first focusable element

---

## 12. Deployment

Recommended: **Netlify** or **Vercel** (both have free tiers, auto-deploy from Git).

```toml
# netlify.toml
[build]
  command = "npm run build:prod"
  publish = "dist"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

### DNS + Domain
- Register `ntsakophysio.co.za` (or similar `.co.za` domain for South African SEO signal)
- HTTPS enforced (automatic with Netlify/Vercel)
- Submit sitemap to Google Search Console

---

## 13. Future Enhancements (Out of Scope)

- WhatsApp Business integration (click-to-chat button)
- Google Maps embed for service area
- Testimonials section
- Online booking form (Cal.com or Calendly embed)
- Blog/articles for content marketing SEO
