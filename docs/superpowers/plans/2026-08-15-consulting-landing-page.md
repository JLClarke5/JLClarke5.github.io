# Consulting Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page static marketing site for Jacob Clarke's SEO/GEO consulting practice, deployable as-is to any static host.

**Architecture:** One `index.html` + one `styles.css`, no framework, no build step. Content is added section-by-section directly into `index.html`; CSS is added alongside each section's task so every task ends in a visually complete, verifiable page state.

**Tech Stack:** Plain HTML5, plain CSS (custom properties for the color palette), no JS framework.

## Global Constraints

- No JavaScript framework, no build tooling, no package.json — plain static files only (per spec Tech Approach)
- Single scrolling page, no additional routes/pages (per spec Scope)
- Primary CTA is a `mailto:` link to `JLClarke5@gmail.com` — no form, no calendar integration (per spec Scope)
- Color palette: hero gradient `#2c4a78` → `#4a6fa8`, CTA amber `#fbbf24`, light section background `#f4f7fb` (per spec Visual Design)
- One service featured: "Ongoing SEO/GEO Strategy" — no other services listed (per spec Page Structure)
- No case studies or client logos (none exist yet) — Proof/About section relies on positioning, not client proof (per spec Page Structure)

---

### Task 1: HTML scaffold, SEO head, and CSS foundation

**Files:**
- Create: `index.html`
- Create: `styles.css`

**Interfaces:**
- Produces: CSS custom properties `--color-navy-dark: #2c4a78`, `--color-navy-light: #4a6fa8`, `--color-amber: #fbbf24`, `--color-bg-light: #f4f7fb`, `--color-text-dark: #1c2b3f`, `--color-text-muted: #5c7290`, `--font-body`, `--font-heading` — later tasks style against these variable names, not raw hex values.

- [ ] **Step 1: Create `index.html` with the document skeleton and SEO head**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jacob Clarke — SEO &amp; GEO Consulting</title>
  <meta name="description" content="Ongoing SEO and GEO (generative engine optimization) strategy for growing businesses — get found in Google and in AI answer engines like ChatGPT.">

  <meta property="og:type" content="website">
  <meta property="og:title" content="Jacob Clarke — SEO & GEO Consulting">
  <meta property="og:description" content="Ongoing SEO and GEO strategy for growing businesses — get found in Google and in AI answer engines like ChatGPT.">
  <meta property="og:image" content="assets/headshot.jpg">

  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main>
  </main>
</body>
</html>
```

- [ ] **Step 2: Create `styles.css` with reset and color/typography variables**

```css
:root {
  --color-navy-dark: #2c4a78;
  --color-navy-light: #4a6fa8;
  --color-amber: #fbbf24;
  --color-bg-light: #f4f7fb;
  --color-text-dark: #1c2b3f;
  --color-text-muted: #5c7290;
  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  --font-heading: var(--font-body);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--font-body);
  color: var(--color-text-dark);
  line-height: 1.5;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
}
```

- [ ] **Step 3: Verify the scaffold renders with no console errors**

Run: `open index.html` (opens in default browser on macOS)
Expected: A blank white page loads with the tab title "Jacob Clarke — SEO & GEO Consulting" and no errors in the browser console.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add HTML scaffold, SEO head, and CSS foundation"
```

---

### Task 2: Optimize and add the headshot image asset

**Files:**
- Create: `assets/headshot.jpg` (optimized copy of `Headshot Blue Shirt.JPG`)

**Interfaces:**
- Consumes: source file `Headshot Blue Shirt.JPG` (3.1MB, already in project root)
- Produces: `assets/headshot.jpg` — later tasks (Task 3) reference this exact path in the hero `<img>` tag.

- [ ] **Step 1: Create the assets directory**

```bash
mkdir -p assets
```

- [ ] **Step 2: Resize and compress the headshot for web use**

The source file is 3.1MB, far too large for a hero image. Use macOS's built-in `sips` to resize to 500px wide (sufficient for a ~100-150px circular display at 2x pixel density) and re-save as JPEG.

```bash
sips -Z 500 -s format jpeg "Headshot Blue Shirt.JPG" --out assets/headshot.jpg
```

- [ ] **Step 3: Verify the output file size and dimensions**

```bash
ls -la assets/headshot.jpg
sips -g pixelWidth -g pixelHeight assets/headshot.jpg
```

Expected: File size under 100KB, width 500px (height proportional, roughly 550-600px given the source's portrait aspect ratio).

- [ ] **Step 4: Commit**

```bash
git add assets/headshot.jpg
git commit -m "Add optimized headshot asset"
```

---

### Task 3: Hero section

**Files:**
- Modify: `index.html` (add hero section inside `<main>`)
- Modify: `styles.css` (add hero styles)

**Interfaces:**
- Consumes: CSS variables from Task 1 (`--color-navy-dark`, `--color-navy-light`, `--color-amber`), `assets/headshot.jpg` from Task 2
- Produces: `.hero`, `.hero-content`, `.hero-photo`, `.cta-button` class names — Task 6 (closing CTA) reuses `.cta-button`.

- [ ] **Step 1: Add the hero markup inside `<main>` in `index.html`**

```html
    <section class="hero">
      <div class="hero-content">
        <p class="hero-name">Jacob Clarke</p>
        <h1>Show up first. In Google. In ChatGPT.</h1>
        <p class="hero-subhead">Ongoing SEO + GEO strategy that keeps your business visible everywhere people — and AI — search.</p>
        <a class="cta-button" href="mailto:JLClarke5@gmail.com">Email me</a>
      </div>
      <img class="hero-photo" src="assets/headshot.jpg" alt="Portrait of Jacob Clarke">
    </section>
```

- [ ] **Step 2: Add hero styles to `styles.css`**

```css
.hero {
  background: linear-gradient(135deg, var(--color-navy-dark), var(--color-navy-light));
  color: #fff;
  padding: 4rem 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3rem;
  flex-wrap: wrap;
}

.hero-content {
  max-width: 32rem;
}

.hero-name {
  font-weight: 800;
  font-size: 0.9rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  margin-bottom: 1rem;
  opacity: 0.85;
}

.hero h1 {
  font-size: 2.5rem;
  font-weight: 800;
  line-height: 1.2;
  margin-bottom: 1rem;
}

.hero-subhead {
  font-size: 1.1rem;
  color: #dbe6f5;
  margin-bottom: 1.5rem;
}

.cta-button {
  display: inline-block;
  background: var(--color-amber);
  color: #1e1b4b;
  font-weight: 700;
  text-decoration: none;
  padding: 0.75rem 1.75rem;
  border-radius: 6px;
  font-size: 1rem;
}

.hero-photo {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid #fff;
  flex-shrink: 0;
}
```

- [ ] **Step 3: Verify in browser**

Run: `open index.html`
Expected: Blue gradient hero section fills the viewport width, headline "Show up first. In Google. In ChatGPT." displays in large bold white text, amber "Email me" button is visible, circular headshot photo displays on the right (or below on narrow windows, since the flex container wraps).

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add hero section"
```

---

### Task 4: Services section

**Files:**
- Modify: `index.html` (add services section)
- Modify: `styles.css` (add services styles)

**Interfaces:**
- Consumes: CSS variables from Task 1 (`--color-bg-light`, `--color-text-muted`)
- Produces: `.services`, `.service-card` class names — no downstream task depends on these directly.

- [ ] **Step 1: Add the services markup inside `<main>` in `index.html`, after the hero section**

```html
    <section class="services">
      <div class="service-card">
        <h2>Ongoing SEO/GEO Strategy</h2>
        <p>Search has split in two. People still Google you — but they're also asking ChatGPT, Perplexity, and Gemini for recommendations. I run an ongoing strategy that keeps your business ranking in classic search <em>and</em> getting cited in AI answers: technical audits, content built for both search crawlers and language models, structured data AI engines can actually parse, and regular reporting so you always know where you stand.</p>
        <p class="service-fit">Built for growing service businesses and brands who want steady, compounding visibility — not a one-time audit that gathers dust.</p>
      </div>
    </section>
```

- [ ] **Step 2: Add services styles to `styles.css`**

```css
.services {
  background: var(--color-bg-light);
  padding: 4rem 2rem;
  display: flex;
  justify-content: center;
}

.service-card {
  max-width: 40rem;
}

.service-card h2 {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--color-navy-dark);
  margin-bottom: 1rem;
}

.service-card p {
  margin-bottom: 1rem;
  color: var(--color-text-dark);
}

.service-fit {
  color: var(--color-text-muted);
  font-style: italic;
}
```

- [ ] **Step 3: Verify in browser**

Run: `open index.html`
Expected: Below the hero, a light-blue-background section shows the "Ongoing SEO/GEO Strategy" heading in navy, followed by the description paragraph and the italicized "who it's for" line.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add services section"
```

---

### Task 5: Proof/About section

**Files:**
- Modify: `index.html` (add about section)
- Modify: `styles.css` (add about styles)

**Interfaces:**
- Consumes: CSS variables from Task 1 (`--color-text-dark`)
- Produces: `.about` class name — no downstream task depends on it.

- [ ] **Step 1: Add the about markup inside `<main>` in `index.html`, after the services section**

```html
    <section class="about">
      <h2>Why SEO and GEO together</h2>
      <p>I'm Jacob Clarke, a marketing consultant who works as a fractional CMO for growing service businesses. For years, ranking in Google was the whole game. That's no longer true — a growing share of the people looking for a business like yours are asking an AI assistant instead of typing into a search bar, and most sites aren't built to be found that way.</p>
      <p>My work sits at that intersection: the same technical and content fundamentals that earn strong Google rankings, extended and adapted so AI answer engines can find, trust, and cite your business too. It's one ongoing strategy, not two separate projects.</p>
    </section>
```

- [ ] **Step 2: Add about styles to `styles.css`**

```css
.about {
  padding: 4rem 2rem;
  max-width: 40rem;
  margin: 0 auto;
}

.about h2 {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--color-navy-dark);
  margin-bottom: 1rem;
}

.about p {
  margin-bottom: 1rem;
  color: var(--color-text-dark);
}
```

- [ ] **Step 3: Verify in browser**

Run: `open index.html`
Expected: Below the services section, a white-background section shows "Why SEO and GEO together" heading followed by two paragraphs of bio copy, centered with readable line length.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add about section"
```

---

### Task 6: Contact/closing CTA section and footer

**Files:**
- Modify: `index.html` (add closing CTA section and footer, close `<main>`)
- Modify: `styles.css` (add closing/footer styles)

**Interfaces:**
- Consumes: `.cta-button` class from Task 3
- Produces: `.closing-cta`, `footer` styles — final section, no downstream task depends on it.

- [ ] **Step 1: Add the closing CTA and footer markup inside `<main>` in `index.html`, after the about section**

```html
    <section class="closing-cta">
      <h2>Ready to show up everywhere people search?</h2>
      <a class="cta-button" href="mailto:JLClarke5@gmail.com">Email me</a>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Jacob Clarke</p>
  </footer>
```

- [ ] **Step 2: Add closing/footer styles to `styles.css`**

```css
.closing-cta {
  background: linear-gradient(135deg, var(--color-navy-dark), var(--color-navy-light));
  color: #fff;
  padding: 4rem 2rem;
  text-align: center;
}

.closing-cta h2 {
  font-size: 1.75rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
}

footer {
  padding: 1.5rem 2rem;
  text-align: center;
  color: var(--color-text-muted);
  font-size: 0.85rem;
}
```

- [ ] **Step 3: Verify in browser**

Run: `open index.html`
Expected: Below the about section, a blue-gradient closing section shows "Ready to show up everywhere people search?" with an amber "Email me" button, followed by a small copyright footer line.

- [ ] **Step 4: Verify the mailto link works**

Click the "Email me" button in either the hero or closing CTA.
Expected: Default mail client opens a new message addressed to `JLClarke5@gmail.com`.

- [ ] **Step 5: Commit**

```bash
git add index.html styles.css
git commit -m "Add closing CTA and footer"
```

---

### Task 7: JSON-LD structured data

**Files:**
- Modify: `index.html` (add structured data script to `<head>`)

**Interfaces:**
- Consumes: none
- Produces: none (terminal task for SEO metadata, no downstream dependency)

- [ ] **Step 1: Add a `Person` + service `JSON-LD` block to `<head>` in `index.html`, just before `</head>`**

```html
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Jacob Clarke",
    "jobTitle": "SEO & GEO Consultant",
    "email": "mailto:JLClarke5@gmail.com",
    "image": "assets/headshot.jpg",
    "makesOffer": {
      "@type": "Offer",
      "itemOffered": {
        "@type": "Service",
        "name": "Ongoing SEO/GEO Strategy",
        "description": "Ongoing search engine optimization and generative engine optimization strategy for growing businesses, covering technical audits, content strategy, and structured data for both traditional search engines and AI answer engines."
      }
    }
  }
  </script>
```

- [ ] **Step 2: Verify the JSON-LD is valid**

```bash
python3 -c "
import re, json
html = open('index.html').read()
m = re.search(r'<script type=\"application/ld\+json\">(.*?)</script>', html, re.S)
json.loads(m.group(1))
print('Valid JSON-LD')
"
```

Expected: `Valid JSON-LD` printed with no exception.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Add JSON-LD structured data"
```

---

### Task 8: robots.txt and sitemap.xml

**Files:**
- Create: `robots.txt`
- Create: `sitemap.xml`

**Interfaces:**
- Consumes: none
- Produces: none

- [ ] **Step 1: Create `robots.txt`**

```
User-agent: *
Allow: /

Sitemap: https://jacobclarke.dev/sitemap.xml
```

- [ ] **Step 2: Create `sitemap.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://jacobclarke.dev/</loc>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

Note: `jacobclarke.dev` is a placeholder domain — update both files with the real domain once hosting is chosen (tracked as out of scope in the design spec).

- [ ] **Step 3: Verify `sitemap.xml` is well-formed XML**

```bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml'); print('Valid XML')"
```

Expected: `Valid XML` printed with no exception.

- [ ] **Step 4: Commit**

```bash
git add robots.txt sitemap.xml
git commit -m "Add robots.txt and sitemap.xml"
```

---

### Task 9: Responsive styles and final cross-viewport verification

**Files:**
- Modify: `styles.css` (add mobile breakpoint rules)

**Interfaces:**
- Consumes: all class names from Tasks 3-6 (`.hero`, `.hero-content`, `.hero-photo`, `.service-card`, `.about`, `.closing-cta`)
- Produces: none (final polish task)

- [ ] **Step 1: Add a mobile breakpoint to `styles.css`**

```css
@media (max-width: 640px) {
  .hero {
    padding: 3rem 1.5rem;
    text-align: center;
    flex-direction: column-reverse;
  }

  .hero h1 {
    font-size: 1.85rem;
  }

  .hero-photo {
    width: 120px;
    height: 120px;
  }

  .services,
  .about,
  .closing-cta {
    padding: 3rem 1.5rem;
  }
}
```

- [ ] **Step 2: Verify at mobile width**

Open `index.html` in a browser, open dev tools, set viewport to 375x812 (iPhone-sized).
Expected: Hero photo stacks above the text and headline/button, no horizontal scrollbar appears, all text remains readable without overlapping.

- [ ] **Step 3: Verify at tablet width**

Set viewport to 768x1024.
Expected: Layout matches the desktop hero (photo beside text) since 768px is above the 640px breakpoint; no overlapping or overflow.

- [ ] **Step 4: Verify at desktop width**

Set viewport to 1440x900 (or resize browser to full width).
Expected: Hero, services, about, and closing CTA sections are all centered with comfortable margins, no content stretches edge-to-edge unreadably.

- [ ] **Step 5: Commit**

```bash
git add styles.css
git commit -m "Add responsive breakpoint for mobile"
```

---

## Post-Implementation (not part of this plan)

- Choose a hosting provider and deploy
- Replace the `jacobclarke.dev` placeholder domain in `robots.txt` and `sitemap.xml` with the real domain
- Register a custom domain if desired (or use the `JLClarke5.github.io` GitHub Pages URl, currently returning 404 with no site published)
