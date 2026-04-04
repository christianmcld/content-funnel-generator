# Content Funnel Generator

A Claude Code skill that automates the entire content-to-lead pipeline. Give it a topic, keyword, and description — it generates a PDF lead magnet, builds a landing page, deploys to Vercel, uploads to Google Drive, and produces GoHighLevel automation config. All in one run.

Built by [CMNDSHFT](https://commandshiftai.com) — AI Skills for Business Owners.

## What It Does

```
You film a video
        |
        v
Run this skill with topic + keyword + description
        |
        +---> [1] PDF Lead Magnet (branded, multi-page)
        |
        +---> [2] Landing Page (email capture, conversion-optimized)
        |
        +---> [3] Google Drive Upload (public link for download)
        |
        +---> [4] Vercel Deployment (live URL in seconds)
        |
        +---> [5] GHL Workflow Config (Instagram comment automation)
        |
        v
Post your video with "Comment KEYWORD for the free guide"
        |
        v
Someone comments KEYWORD on Instagram
        |
        v
GHL auto-replies on comment + sends DM with landing page link
        |
        v
Lead lands on page, enters email, downloads PDF
        |
        v
15 min later: follow-up DM invites them to your community
```

**Time to build this manually:** 2-3 days.
**Time with this skill:** One Claude Code session.

## Prerequisites

| Tool | Required For | Install |
|---|---|---|
| **Claude Code** | Running the skill | [claude.ai/code](https://claude.ai/code) |
| **Vercel CLI** | Landing page deployment | `npm i -g vercel` |
| **Playwright** | PDF rendering (optional) | `npx playwright install chromium` |
| **Google Drive API** | PDF upload + public sharing | Google Workspace MCP or manual upload |
| **GoHighLevel** | Instagram comment automation | [gohighlevel.com](https://gohighlevel.com) |

Playwright and Google Drive are optional — the skill degrades gracefully and gives you manual instructions if they're not available.

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/cmndshft/content-funnel-generator.git \
  ~/.claude/skills/content-funnel-generator
```

Or copy manually:

```bash
mkdir -p ~/.claude/skills/content-funnel-generator
cp -r /path/to/content-funnel-generator/* ~/.claude/skills/content-funnel-generator/
```

The skill directory should look like this:

```
content-funnel-generator/
  skill.md                              # Skill definition (Claude reads this)
  README.md                             # This file
  templates/
    pdf-template.html                   # PDF lead magnet HTML template
    landing-page-template.html          # Landing page HTML template
    ghl-workflow.json                   # GHL workflow automation template
```

## Usage

### Basic

```
Build a content funnel for my video about AI thumbnail generation.
Keyword: THUMBNAIL
Description: A system that generates scroll-stopping YouTube thumbnails
in 30 seconds using Claude and Playwright.
```

### With Options

```
Build a content funnel:
- Topic: Inbox Zero Automation
- Keyword: INBOX
- Description: An AI system that triages, drafts, and sends email responses
  so you never touch your inbox again
- Label: PLAYBOOK
- CTA URL: https://skool.com/cmndshft
```

### What You Get

After running, you'll have:

| Asset | File |
|---|---|
| PDF (HTML source) | `~/content-engine/handouts/{slug}-guide.html` |
| PDF (rendered) | `~/content-engine/handouts/{slug}-guide.pdf` |
| Landing page | `~/content-engine/landing-pages/{slug}.html` |
| GHL workflow | `~/content-engine/ghl-workflows/{slug}-workflow.json` |

Plus live URLs:
- Landing page on Vercel (e.g., `https://ai-thumbnail-generator.vercel.app`)
- PDF on Google Drive (public download link)

And a GHL setup checklist you can follow step-by-step.

## The Pipeline in Detail

### 1. PDF Lead Magnet

A 4-page branded guide rendered as print-optimized HTML:

- **Page 1 — Cover:** Badge, title, subtitle, "What You'll Learn" box
- **Page 2 — Sections 01 + 02:** What it does + the components
- **Page 3 — Sections 03 + 04:** Results you can expect + how it works
- **Page 4 — CTA:** Drive to community with benefits list

The PDF uses CMNDSHFT branding: lime accent (#cafd00), Space Grotesk headings, Inter body text, soft shadows, dark CTA blocks.

### 2. Landing Page

A standalone, conversion-optimized HTML page with:

- Sticky frosted-glass nav bar
- Hero section with lime badge + benefit headline
- Email capture form (posts to `/api/capture-lead`)
- Value props grid (2x2 cards with lime checkmarks)
- Dark sales copy section with grain texture
- Bottom CTA with Instagram keyword hint
- URL parameter auto-fill for GHL DM integration

When someone arrives via GHL DM (with `?name=X&email=Y` params), the form auto-submits and shows the download immediately. Zero friction.

### 3. Google Drive Upload

The rendered PDF gets uploaded to a "CMNDSHFT Lead Magnets" folder on Google Drive with public sharing enabled. The download URL is injected back into the landing page.

### 4. Vercel Deployment

The landing page deploys as a static site to Vercel. No build step, no framework — just an `index.html`. Live in seconds.

### 5. GHL Workflow Config

A complete Instagram comment automation workflow:

```
Trigger: Comment containing "KEYWORD" on published post
  |
  +---> Reply on comment ("Sent! Check your DMs...")
  |
  +---> Send DM with landing page link + merge fields
  |
  +---> Wait 15 minutes
  |
  +---> Send follow-up DM with community invite
```

The JSON config includes every step, message template, and merge field. The setup guide walks you through building it in GHL click-by-click.

## Customization

### Change the Branding

Edit the CSS variables in both template files (`templates/pdf-template.html` and `templates/landing-page-template.html`):

```css
:root {
  --bg: #f9f9f9;          /* Page background */
  --accent: #cafd00;       /* Primary accent (lime) */
  --accent-on: #516700;    /* Text on accent */
  --dark: #0e0e0e;         /* Dark sections */
  --border: #e5e2e1;       /* Card borders */
}
```

### Change the Fonts

Update the Google Fonts import URL and `font-family` declarations in both templates:

```css
/* Current: Space Grotesk + Inter + Manrope */
--font-display: 'Space Grotesk', system-ui, sans-serif;
--font-body: 'Inter', system-ui, sans-serif;
--font-label: 'Manrope', system-ui, sans-serif;
```

### Change the GHL Workflow Messages

Edit `templates/ghl-workflow.json` to customize:
- Comment reply text (step 1)
- DM message templates (steps 2 and 4)
- Wait duration (step 3, default 15 minutes)
- Community URL

### Change the Instagram Page

In `templates/ghl-workflow.json`, update the trigger config:

```json
"page_name": "your-instagram-handle"
```

### Change Output Directories

The skill.md defines where files are saved. Edit the "File Output Locations" section to change paths.

## Design System Reference

The CMNDSHFT design system used across all generated assets:

| Element | Value |
|---|---|
| Primary Accent | `#cafd00` (lime) |
| Text on Accent | `#516700` (dark olive) |
| Background | `#f9f9f9` (light grey) |
| Body Text | `#0e0e0e` (near black) |
| Dark Sections | `#0e0e0e` |
| Headlines | Space Grotesk 700 |
| Body | Inter 400 |
| Labels | Manrope 600-700, uppercase |
| Border Radius | 0.5rem |
| Shadows | Soft (no hard offset) |

## Troubleshooting

**Vercel CLI not found:**
Install with `npm i -g vercel` and run `vercel login` once.

**Google Drive upload fails:**
The skill will save the PDF locally and give you manual upload instructions. Upload to Drive, set "Anyone with the link can view", and paste the download URL into the landing page HTML.

**Playwright not available for PDF rendering:**
Open the HTML file in any browser, press Cmd+P (or Ctrl+P), and save as PDF with Letter size and zero margins.

**GHL workflow not triggering:**
Check that your Instagram Business/Creator account is connected to GHL via a Facebook Page. The trigger requires "Published Post" and "First Level Comment" — story comments and replies won't fire it.

## License

MIT License. Use it, fork it, rebrand it, sell it. Just don't claim you built Claude Code.

---

Built with Claude Code by [CMNDSHFT](https://commandshiftai.com).
