# Design: Jacob Clarke SEO/GEO Consulting Landing Page

## Purpose

A single-page marketing website for Jacob Clarke's personal SEO/GEO consulting
practice. Primary goal is lead generation: convert visitors into email
inquiries about the ongoing SEO/GEO strategy service.

## Scope

- Single scrolling HTML page, no multi-page navigation
- No CMS, no backend, no build tooling
- One core service featured: **Ongoing SEO/GEO Strategy**
- Primary CTA: `mailto:` link (no form, no calendar integration)
- Hosting platform not yet decided — build hosting-agnostic (must work as a
  plain static site deployable to GitHub Pages, Vercel, Netlify, or similar
  with zero configuration)

## Tech Approach

Plain static HTML + CSS, no JavaScript framework, no build step.

**Why:** the site has no dynamic content and no CMS need. A framework
(Astro, Next.js) would add build tooling and dependencies for zero runtime
benefit. Plain HTML/CSS is the fastest to build, easiest to hand-edit in
VS Code, deploys anywhere with no configuration, and loads fast — which
matters directly for SEO ranking and GEO (AI answer engine) crawlability.

Files:
- `index.html`
- `styles.css`
- `Headshot Blue Shirt.JPG` (already in project root, used in hero)
- `sitemap.xml`
- `robots.txt`

## Visual Design

**Style direction:** Bold & Confident, re-tuned to a blue palette pulled from
the subject's shirt color in the headshot (Option A + photo, selected during
brainstorming).

- Hero background: gradient `#2c4a78` → `#4a6fa8`
- Primary CTA color: amber `#fbbf24` (high contrast against the blue gradient)
- Body/text sections: white or light background (`#f4f7fb`) with dark navy
  text for readability
- Headshot: circular crop, placed in the hero next to the headline, white
  border
- Typography: bold, punchy headline treatment (large, heavy weight for the
  hero headline; restrained for body copy)

## Page Structure (single page, top to bottom)

1. **Hero**
   - Name: "Jacob Clarke"
   - Headline: "Show up first. In Google. In ChatGPT."
   - Subhead: one line on ongoing SEO + GEO strategy
   - CTA button: "Email me" (`mailto:` link)
   - Circular headshot image, positioned beside the headline

2. **Services**
   - Single focused block: "Ongoing SEO/GEO Strategy"
   - What it includes, who it's for — real drafted copy, not lorem ipsum

3. **Proof / About**
   - Short bio establishing credibility: background, why SEO+GEO combined
     matters now
   - No client logos or case studies yet (none exist) — leans on expertise
     and positioning; structured so proof elements can be added later
     without a redesign

4. **Contact / Closing CTA**
   - Repeat of the `mailto:` CTA
   - Short closing line

## Content

No existing copy. Real (non-placeholder) draft copy will be written for all
sections during implementation, covering: hero headline/subhead, service
description, bio, and closing CTA line. User will refine after first draft.

## SEO / GEO Technical Requirements

Since the site markets SEO/GEO services, it should model good practice:

- Semantic HTML5 (`<header>`, `<main>`, `<section>`, `<footer>`, proper
  heading hierarchy)
- `<title>` and meta description tuned for the target offering
- Open Graph tags (`og:title`, `og:description`, `og:image` using the
  headshot, `og:type`)
- JSON-LD structured data: `Person` (Jacob Clarke) and `Service`/
  `Organization` schema describing the consulting offering
- `sitemap.xml` and `robots.txt` at site root
- No render-blocking JS, minimal asset weight, fast load

## Testing / Verification

No application logic to unit test. Verification before calling this done:

- Valid HTML (no structural errors)
- Visual check at mobile, tablet, and desktop widths in the browser
- `mailto:` link opens the mail client correctly
- Headshot renders correctly and is reasonably sized/optimized (source file
  is 3.1MB — will be resized/compressed for web use)

## Out of Scope (for this iteration)

- Contact form / calendar booking integration
- Blog or additional pages
- Case studies / client proof (no content exists yet)
- Hosting/deployment setup (decided and executed separately once site is
  built)
