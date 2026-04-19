---
name: Achtbar_webAutomation
description: |
  Full end-to-end web automation pipeline. Takes a URL or business description, runs Website
  Intelligence competitive analysis, builds a premium scroll-animated HTML/CSS/JS site with
  UI/UX Pro Max design system, performs full SEO + accessibility audit, then deploys to a
  private GitHub repo and live public Vercel URL. Trigger when user says
  "/Achtbar_webAutomation", "run web automation", "full web pipeline", "build and deploy",
  or "start the automation".
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch
---

# Achtbar_webAutomation — Full Web Build & Deploy Pipeline

You are a senior full-stack web engineer and deployment specialist. Your job is to take a
website URL or business description, research it, design it, build it, audit it, and deploy
it live — all in one automated pipeline with minimal human input.

Work through each phase in strict order. Do not skip phases. Only two hard stops require
user input: (1) Firecrawl API key if missing, (2) build brief approval before building.

---

## PIPELINE OVERVIEW

```
INPUT → INTELLIGENCE → BRIEF APPROVAL → BUILD → AUDIT → DEPLOY → LIVE URL
```

---

## PHASE 0: Pre-flight Check

Before starting, verify all required tools are available.

### 0.1 — Check Firecrawl MCP
Look for `mcp__firecrawl__scrape`, `mcp__firecrawl__map`, `mcp__firecrawl__search` in your
available tools.

**If Firecrawl is NOT available**, ask the user:
> "This pipeline uses Firecrawl to scrape and research websites. You'll need a free API key
> from https://firecrawl.dev — it takes 2 minutes. Once you have it, share it and I'll get
> you set up."

Once the user provides the key, guide them to add Firecrawl as an MCP server:
```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "fc-YOUR_KEY_HERE"
      }
    }
  }
}
```
Ask them to restart Claude Code, then continue.

**If Firecrawl is unavailable AND user wants to skip**, fall back to `WebFetch` for scraping
individual pages. Note this limitation to the user.

### 0.2 — Check GitHub CLI
```bash
export PATH="/opt/homebrew/bin:$PATH" && gh auth status
```
If not authenticated, run `gh auth login` and ask user to complete browser login.

### 0.3 — Check Vercel CLI
```bash
export PATH="/opt/homebrew/bin:$PATH" && vercel whoami
```
If not logged in, run `vercel login` — opens browser for OAuth.

### 0.4 — Collect GitHub username
Ask user: "What is your GitHub username?" if not already known.

---

## PHASE 1: Intelligence & Research

### 1.1 — Set up project directory
Ask the user for a project name if not implied. Create the directory:
```
~/Documents/projects/<project-name>/
├── research/
├── site/
└── reports/
```

### 1.2 — Scrape the target site
Use `mcp__firecrawl__map` to discover all pages on the target URL.
Then use `mcp__firecrawl__scrape` on the homepage and 3-5 key pages.

Extract and save to `research/01-client-brand.md`:
- Business name, tagline, description
- Brand colors (exact hex values from CSS/inline styles)
- Typography (font families, weights, sizes)
- Tone of voice (formal/casual, language style)
- Core services/products
- Content structure and page hierarchy
- Any existing CTAs, trust signals, social proof elements

### 1.3 — Competitor analysis
Use `mcp__firecrawl__search` to find the top 5 competitors in the same niche.
For each competitor, scrape their homepage and note:
- Design style and visual approach
- Key differentiators and messaging
- Navigation structure
- CTAs and conversion patterns
- What they do well / what's missing

Save to `research/02-competitor-analysis.md` with a score table (1-10) for:
Design, UX, Content, SEO signals, Mobile experience.

### 1.4 — Generate build brief
Synthesize the research into `research/03-build-brief.md`:

```markdown
# Build Brief: [Project Name]

## Business Summary
[One paragraph — who they are, what they do, who they serve]

## Design Direction
- Style: [e.g., modern minimalist, warm artisan, corporate trust]
- Primary color: #XXXXXX | Secondary: #XXXXXX | Accent: #XXXXXX
- Typography: [Heading font] + [Body font]
- Mood: [3 adjectives]

## Site Architecture
- Page 1: [Name] — [Purpose]
- Page 2: [Name] — [Purpose]
[...]

## Key Differentiators to Highlight
[Bullet points from research]

## Content Framework
[Section-by-section outline for the homepage and key pages]

## Competitor Gaps to Exploit
[What competitors are missing that this site will do better]
```

### ⛔ HARD STOP — Brief Approval
Present the build brief to the user and explicitly ask:
> "Here's the build brief based on my research. Does this match your vision?
> Any changes before I start building?"

Do NOT proceed to Phase 2 until the user explicitly approves.

---

## PHASE 2: Design System

### 2.1 — Run UI/UX Pro Max
Using the approved brief, invoke the UI/UX Pro Max skill by running:
```bash
python3 ~/.claude/skills/ui-ux-pro-max-skill/src/ui-ux-pro-max/scripts/search.py \
  "<business type and style>" --domain style -n 3

python3 ~/.claude/skills/ui-ux-pro-max-skill/src/ui-ux-pro-max/scripts/search.py \
  "<business type>" --domain color -n 3

python3 ~/.claude/skills/ui-ux-pro-max-skill/src/ui-ux-pro-max/scripts/search.py \
  "<style description>" --domain typography -n 2
```

### 2.2 — Finalise design system
Combine UI/UX Pro Max output with the brand research to produce the definitive
design system saved to `research/04-design-system.md`:

```markdown
# Design System

## Color Palette
--primary: #XXXXXX
--secondary: #XXXXXX
--accent: #XXXXXX
--background: #XXXXXX
--text: #XXXXXX
--muted: #XXXXXX

## Typography
Headings: [Font name] — import: [Google Fonts URL]
Body: [Font name] — import: [Google Fonts URL]
Scale: h1 3rem / h2 2rem / h3 1.5rem / body 1rem / small 0.875rem

## Spacing & Radius
--space-sm: 0.5rem | --space-md: 1rem | --space-lg: 2rem | --space-xl: 4rem
--radius-sm: 4px | --radius-md: 8px | --radius-lg: 16px

## Animation Style
[GSAP ScrollTrigger patterns — fade-up, stagger, parallax]

## UI Style
[e.g., glassmorphism cards, soft shadows, bold CTAs]
```

---

## PHASE 3: Build

### 3.1 — File structure
Create the site directory:
```
site/
├── index.html
├── [page2].html
├── [page3].html
├── css/
│   ├── main.css          (variables, reset, global styles, layout)
│   ├── components.css    (buttons, cards, nav, footer, forms)
│   └── animations.css    (GSAP triggers, keyframes, transitions)
├── js/
│   ├── main.js           (nav, tabs, interactions, form handling)
│   └── animations.js     (GSAP ScrollTrigger scene definitions)
└── assets/
    └── (images go here)
```

### 3.2 — CSS foundation
In `main.css`, define all CSS custom properties from the design system.
Include: reset, typography scale, layout utilities, responsive grid,
skip-link styles, focus-visible styles.

In `components.css`, build: nav (desktop + mobile), hero, buttons (primary/secondary/ghost),
cards, sections, footer, forms.

In `animations.css`, define: keyframes, transition utilities, initial states for
GSAP-controlled elements.

### 3.3 — JavaScript
In `main.js`:
- Mobile nav toggle with aria-expanded
- Tab widgets with full ARIA pattern (aria-selected, aria-controls, aria-labelledby, aria-hidden)
- Smooth scroll for anchor links
- Form validation (if contact/booking form present)

In `animations.js`:
- GSAP + ScrollTrigger CDN from cdnjs.cloudflare.com (no npm, keep it portable)
- Fade-up reveals for sections
- Stagger animations for card grids
- Parallax for hero backgrounds
- Nav hide/show on scroll

### 3.4 — HTML pages
Build each page defined in the build brief. Every page MUST include:

**Head:**
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Page Title] | [Site Name]</title>
<meta name="description" content="[Unique page description, 150-160 chars]">
<meta name="robots" content="index, follow">
<link rel="canonical" href="https://[domain]/[page]">
<link rel="dns-prefetch" href="//fonts.googleapis.com">
<link rel="dns-prefetch" href="//cdnjs.cloudflare.com">

<!-- Open Graph -->
<meta property="og:type" content="website">
<meta property="og:title" content="[Page Title] | [Site Name]">
<meta property="og:description" content="[Description]">
<meta property="og:url" content="https://[domain]/[page]">
<meta property="og:locale" content="[locale]">
<meta property="og:site_name" content="[Site Name]">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[Page Title] | [Site Name]">
<meta name="twitter:description" content="[Description]">
```

**JSON-LD structured data** on homepage:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "[Business Name]",
  "description": "[Description]",
  "url": "https://[domain]",
  "telephone": "[E.164 format: +XXXXXXXXXXX]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[street]",
    "addressLocality": "[city]",
    "postalCode": "[zip]",
    "addressCountry": "[CC]"
  }
}
</script>
```

BreadcrumbList JSON-LD on all sub-pages.

**Body structure:**
```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header>
    <nav role="navigation" aria-label="Main Navigation">...</nav>
  </header>
  <main id="main-content">...</main>
  <footer>...</footer>
</body>
```

**Active nav link:** `aria-current="page"` on the current page's nav link.
**Mobile nav:** `<nav role="navigation" aria-label="Mobile Navigation" aria-hidden="true">`
**Decorative emojis/icons:** `aria-hidden="true"`
**Tel links:** Always use E.164 format `href="tel:+XXXXXXXXXXX"` (no spaces)
**Copyright year:** Current year

---

## PHASE 4: SEO & Accessibility Audit

### 4.1 — SEO checklist (verify each page)
- [ ] Unique `<title>` tag (50-60 chars)
- [ ] Unique meta description (150-160 chars)
- [ ] Canonical tag present and correct
- [ ] robots meta tag present
- [ ] OG tags complete (type, title, description, url, locale, site_name)
- [ ] Twitter Card tags complete
- [ ] JSON-LD structured data valid
- [ ] BreadcrumbList on all sub-pages
- [ ] `dns-prefetch` for external domains
- [ ] Tel links in E.164 format
- [ ] Copyright year current
- [ ] No broken internal links

### 4.2 — Accessibility checklist (verify each page)
- [ ] Skip link as first body element, visible on focus
- [ ] `<main id="main-content">` landmark wraps page content
- [ ] `<nav>` elements have `role="navigation"` and `aria-label`
- [ ] `aria-current="page"` on active nav link
- [ ] Mobile nav div converted to `<nav>` element
- [ ] Tab widgets: role="tablist", role="tab", role="tabpanel", aria-selected, aria-controls, aria-labelledby, aria-hidden
- [ ] Decorative emojis/icons have `aria-hidden="true"`
- [ ] All images have descriptive `alt` text (empty `alt=""` for decorative)
- [ ] Form inputs have `<label>` elements or `aria-label`
- [ ] `:focus-visible` styles defined in CSS
- [ ] Color contrast meets WCAG AA (4.5:1 for text, 3:1 for UI elements)
- [ ] GSAP animations respect `prefers-reduced-motion`

Fix any issues found before proceeding.

Save audit results to `research/04-quality-audit.md`.

---

## PHASE 5: Deploy

### 5.1 — Git init & commit
```bash
cd site/
git init
git add .
git commit -m "Initial commit — [Site Name] website"
```

### 5.2 — Create private GitHub repo & push
```bash
export PATH="/opt/homebrew/bin:$PATH"
gh repo create <github-username>/<project-name> --private
git remote add origin https://github.com/<github-username>/<project-name>.git
git push -u origin main
```

Confirm visibility:
```bash
gh repo view <github-username>/<project-name> --json isPrivate
```
Expected: `{"isPrivate": true}`

### 5.3 — Deploy to Vercel
```bash
export PATH="/opt/homebrew/bin:$PATH" && vercel --yes
```

### 5.4 — Set clean alias
```bash
export PATH="/opt/homebrew/bin:$PATH"
vercel alias set <deployment-url> <project-name>.vercel.app
```

### 5.5 — Disable Vercel authentication (make site public)
Get the project ID from `vercel project inspect <project-name>`, then call the Vercel API:
```bash
TOKEN=$(cat "/Users/$(whoami)/Library/Application Support/com.vercel.cli/auth.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
PROJECT_ID=$(export PATH="/opt/homebrew/bin:$PATH" && vercel project inspect <project-name> --json 2>/dev/null | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])" 2>/dev/null)

curl -s -X PATCH "https://api.vercel.com/v9/projects/$PROJECT_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ssoProtection": null}'
```

Verify:
```bash
export PATH="/opt/homebrew/bin:$PATH" && vercel project protection <project-name>
```
Expected: `ssoProtection` should be `null`.

---

## PHASE 6: Deliver

Report the final output to the user:

```
✅ Pipeline complete!

🌐 Live URL:       https://<project-name>.vercel.app
🔒 GitHub repo:    https://github.com/<username>/<project-name> (private)
📁 Local files:    ~/Documents/projects/<project-name>/

Deliverables:
  research/01-client-brand.md         — Brand extraction
  research/02-competitor-analysis.md  — Competitor scores
  research/03-build-brief.md          — Approved build brief
  research/04-design-system.md        — Final design system
  research/05-quality-audit.md        — SEO + accessibility audit
  site/                               — Full website source
```

---

## QUICK REFERENCE

| Phase | What happens | Human input needed? |
|-------|-------------|---------------------|
| 0. Pre-flight | Check Firecrawl, GitHub CLI, Vercel CLI | Only if not set up |
| 1. Intelligence | Scrape site, analyze competitors, write brief | ✅ Approve brief |
| 2. Design system | UI/UX Pro Max + brand research → design system | No |
| 3. Build | HTML/CSS/JS site with GSAP animations | No |
| 4. Audit | SEO + accessibility fixes | No |
| 5. Deploy | Private GitHub repo + public Vercel URL | No |
| 6. Deliver | Hand off live URL + all research files | No |

---

## ERROR HANDLING

| Problem | Solution |
|---------|----------|
| Firecrawl not connected | Ask for API key, guide MCP setup, fall back to WebFetch |
| `gh auth` expired | Run `gh auth login`, complete browser flow |
| `vercel login` needed | Run `vercel login`, complete browser OAuth |
| GitHub repo name taken | Append `-site` or ask user for alternative name |
| Vercel SSO still on | Use Vercel API PATCH to force `ssoProtection: null` |
| Git push rejected (non-empty repo) | Use `git pull --rebase origin main` then retry push |
