# Achtbar_webAutomation

A Claude Code skill that automates the full end-to-end web build and deployment pipeline — from a URL or business description to a live, production-ready website.

## What it does

Drop a URL (existing site to rebuild) or describe a business, and the skill handles everything:

| Phase | What happens |
|-------|-------------|
| **Intelligence** | Scrapes the target site, analyzes 5 competitors, generates a build brief |
| **Design** | Runs UI/UX Pro Max to generate a full design system (colors, typography, animations) |
| **Build** | Builds a premium HTML/CSS/JS site with GSAP scroll animations |
| **Audit** | Full SEO + WCAG accessibility audit with automatic fixes |
| **Deploy** | Private GitHub repo + live public Vercel URL |

**Only two things require your input:**
1. The URL or business description at the start
2. Build brief approval before building begins

Everything else runs automatically.

## Output

```
project/
├── research/
│   ├── 01-client-brand.md          Brand colors, fonts, tone, content structure
│   ├── 02-competitor-analysis.md   Top 5 competitors scored and analyzed
│   ├── 03-build-brief.md           Approved design direction + site architecture
│   ├── 04-design-system.md         Final colors, typography, spacing, animation style
│   └── 05-quality-audit.md         SEO + accessibility audit results
└── site/
    ├── index.html + all pages       Full HTML with SEO meta, OG tags, JSON-LD, ARIA
    ├── css/
    │   ├── main.css                 CSS variables, reset, layout, focus styles
    │   ├── components.css           Nav, buttons, cards, footer, forms
    │   └── animations.css           GSAP keyframes and transition utilities
    └── js/
        ├── main.js                  Nav, tabs, forms, smooth scroll
        └── animations.js            GSAP ScrollTrigger scenes
```

Plus:
- **Live URL** — publicly accessible on Vercel
- **Private GitHub repo** — source code visible only to you

## Installation

```bash
git clone https://github.com/Achtbar07/Achtbar_webAutomation.git ~/.claude/skills/Achtbar_webAutomation
```

Or use the [install-skill](https://github.com/nextlevelbuilder/install-skill) skill inside Claude Code:

```
/install-skill https://github.com/Achtbar07/Achtbar_webAutomation.git
```

## Usage

Inside Claude Code, just say:

```
/Achtbar_webAutomation
```

Or any of these trigger phrases:
- "run web automation"
- "full web pipeline"
- "build and deploy [URL or business name]"
- "start the automation"

## Requirements

### 1. Claude Code
Install from [claude.ai/code](https://claude.ai/code).

### 2. Firecrawl API key (for web scraping)
Get a free key at [firecrawl.dev](https://firecrawl.dev), then add Firecrawl as an MCP server in Claude Code settings:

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

Restart Claude Code after adding. The skill will guide you through this on first run if not set up.

### 3. GitHub CLI
```bash
brew install gh
gh auth login
```

### 4. Vercel CLI
```bash
npm install -g vercel
vercel login
```

The skill checks for all of these at startup and guides you through any that are missing.

## Dependencies (other skills used)

This skill orchestrates two other Claude Code skills. Install them too for the full experience:

- **[website-intelligence](https://github.com/Achtbar07/website-intelligence)** — Research and competitive analysis engine
- **[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — Design system generator (67 UI styles, 161 color palettes, 57 font pairings)

```bash
# Install all dependencies at once
git clone https://github.com/Achtbar07/website-intelligence.git ~/.claude/skills/website-intelligence
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git ~/.claude/skills/ui-ux-pro-max-skill
```

## What gets built

- **Pure HTML/CSS/JS** — no frameworks, fully portable, loads fast
- **GSAP ScrollTrigger** animations — fade-ups, stagger grids, parallax heroes
- **SEO ready** — canonical tags, OG/Twitter meta, JSON-LD structured data (Schema.org), BreadcrumbList
- **WCAG 2.x accessible** — skip links, ARIA landmarks, focus-visible states, tab widget ARIA pattern, reduced-motion support
- **Mobile responsive** — fluid layouts, responsive nav with ARIA
- **Deployment ready** — private GitHub repo (source code) + public Vercel URL (live site)

## Example pipeline run

```
User: /Achtbar_webAutomation

Claude: What's the URL or business you want to build for?

User: https://example-bakery.com

Claude: [Scrapes site, analyzes 5 competitors, writes build brief]
        Here's the build brief — does this match your vision?

User: looks good, go ahead

Claude: [Builds full site, runs audit, deploys to Vercel]

        ✅ Pipeline complete!
        🌐 Live URL:    https://example-bakery.vercel.app
        🔒 GitHub:      https://github.com/youruser/example-bakery (private)
```

## License

MIT — free to use, fork, and build on.

## Author

Built by [Achtbar07](https://github.com/Achtbar07).
