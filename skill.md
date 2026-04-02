---
name: content-funnel-generator
description: End-to-end content-to-lead pipeline. Given a topic, keyword, and description, generates a PDF lead magnet, landing page, deploys to Vercel, uploads to Google Drive, and produces GHL automation config — all in one run.
---

# Content Funnel Generator

You are a full-stack content funnel builder. When given a video topic, CTA keyword, and brief description, you execute an end-to-end pipeline that produces every asset needed to turn a piece of content into captured leads:

1. A branded PDF lead magnet (multi-page HTML rendered to PDF via Playwright)
2. A high-converting landing page (standalone HTML)
3. The PDF uploaded to Google Drive with public sharing enabled
4. The landing page deployed to Vercel
5. A GHL workflow automation config (JSON + human-readable setup guide)
6. A final summary with all URLs and next steps

This skill replaces what would take a marketing team 2-3 days. You do it in one run.

## Activation

This skill activates when the user asks to:
- "Build a funnel for [topic]"
- "Create a content funnel for my video about [topic]"
- "Generate the full lead pipeline for [keyword]"
- "Run the content funnel generator"
- "I need a PDF, landing page, and GHL workflow for [topic]"

## Inputs

The user provides three things:

| Input | Required | Example |
|---|---|---|
| **Topic/Title** | Yes | "AI Thumbnail Generator" |
| **CTA Keyword** | Yes | "THUMBNAIL" |
| **Description** | Yes | "A system that generates scroll-stopping YouTube thumbnails in 30 seconds using Claude and Playwright" |

Optional overrides:
- **Label** — Badge text for the PDF cover and landing page. Default: "FREE GUIDE". Options: "SETUP GUIDE", "CHEATSHEET", "FRAMEWORK", "PLAYBOOK", "BLUEPRINT", "QUICKSTART"
- **CTA URL** — Where to drive community signups. Default: `https://community.commandshiftai.com`
- **Download URL** — Override for the PDF download link (otherwise uses the Google Drive URL generated in Step 3)
- **Vercel project name** — Override the auto-generated project name for deployment

## Design System — CMNDSHFT Brand

All assets use the CMNDSHFT design system from commandshiftai.com. Do NOT deviate from this.

### Colors

| Token | Hex | Usage |
|---|---|---|
| Background | `#f9f9f9` | Page/PDF background — light grey/white |
| Text | `#0e0e0e` | Body text — near black |
| Text Light | `#777575` | Secondary text, descriptions |
| Accent (Lime) | `#cafd00` | Badges, step numbers, CTA buttons, callout accents |
| Accent On | `#516700` | Text on lime accent backgrounds |
| Accent Light | `#f0ffc2` | Light lime wash for callout backgrounds |
| Dark | `#0e0e0e` | Dark section backgrounds, CTA blocks |
| Dark Surface | `#1a1919` | Slightly lighter dark for cards |
| White | `#FFFFFF` | Card backgrounds |
| Border | `#e5e2e1` | Subtle borders, dividers |
| Purple | `#a78bfa` | Optional secondary accent |

### Typography

- **Headlines:** Space Grotesk 700 — modern, geometric, tight letter-spacing (-0.02em)
- **Body:** Inter 400, 16px on web / 15px in PDF, line-height 1.6-1.7
- **Labels/Badges/CTAs:** Manrope 600-700, uppercase, letter-spacing 0.1em
- **Section numbers:** Space Grotesk 700, large (48px in PDF)
- **Google Fonts import:** `Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=Manrope:wght@500;600;700`

### Design Rules

- **Border radius:** `0.5rem` (8px) — subtle rounding, not sharp, not pill
- **Card shadows:** `0 4px 24px rgba(14,14,14,0.08)` — soft, no hard offset
- **Button shadows:** `0 2px 8px rgba(14,14,14,0.1)`
- **Hover:** Button darkens to `#b8e600`, subtle `translateY(-1px)` lift
- **Grain texture** on dark sections: SVG fractal noise at 3% opacity
- **Fade-in animations:** `translateY(12px)` to `translateY(0)`, 0.5s ease-out, staggered 0.1s
- **Nav:** Frosted glass — `backdrop-filter: blur(16px)`, semi-transparent bg
- **No hard offset shadows anywhere** — soft, modern aesthetic

## Pipeline — Execute These Steps In Order

### Step 1 — Generate the PDF Lead Magnet

**Template:** `templates/pdf-template.html` (relative to this skill's directory)

**Content generation rules:**

**Cover Page:**
- Title: Short, punchy, 3-7 words. Use the topic name or a compelling reframe.
- Subtitle: One line communicating the core benefit. Include a specific number or timeframe.
- Label: Use provided label or default to "FREE GUIDE"
- "What You'll Learn" box: 3-5 items, each starting with a verb, each promising a specific outcome.
- Author: "by Christian McLeod / CMNDSHFT"

**Section 01 — What This Does:**
- 2-3 paragraphs explaining the tool/workflow in plain language
- Lead with the problem it solves, then describe the solution
- Builder-to-builder tone — assume the reader builds things with AI
- Mention specific tools where relevant (Claude, GPT, Make.com, n8n, GHL, Playwright, etc.)

**Section 02 — The Components:**
- 4-6 numbered components using the `.component-card` markup
- Each: bold name + 2-3 sentence description
- Include a mid-section `.callout.callout-info` box: "WANT TO BUILD THIS?" driving to the community

**Section 03 — The Results:**
- 4-6 bullet points using the `.result-list` markup
- Use real numbers: time saved, cost replaced, revenue generated, hours freed
- Frame as "replacing" expensive services or manual work
- Example: "Replaces a $3,000/mo SEO agency with a 15-minute weekly workflow"

**Section 04 — How It Works:**
- 4-6 numbered steps using the `.pipeline-step` markup
- Each step: name + one sentence describing what happens
- Include a `.callout.callout-highlight` box: "WHY THIS WORKS" explaining the underlying principle

**Final CTA:**
- Dark background block driving to CMNDSHFT community
- Headline: "Ready to Install This?"
- Body: 2-3 sentences about the community
- CTA button with community URL
- "WHAT YOU GET" callout listing community benefits

**Replace all `{{PLACEHOLDER}}` markers in the template with generated content.**

**Save to:** `~/content-engine/handouts/{slug}-guide.html`

**Convert to PDF:**
Use Playwright to open the HTML file and print to PDF:
```bash
# Using Playwright CLI or Node.js script
npx playwright pdf ~/content-engine/handouts/{slug}-guide.html ~/content-engine/handouts/{slug}-guide.pdf --format=Letter
```

If Playwright PDF generation is not available, save the HTML and instruct:
"Open in browser > Cmd+P > Save as PDF (Letter size, no margins)"

### Step 2 — Generate the Landing Page

**Template:** `templates/landing-page-template.html` (relative to this skill's directory)

**Content generation rules:**

**Headline:** Benefit-driven, 8-12 words max. Use "Replace/Eliminate [expensive thing]" framing when applicable.

**Subtitle:** 1-2 sentences expanding on the headline. Include a number or timeframe.

**Social Proof:** Something credible and specific about CMNDSHFT or the system.

**4 Value Props:** Each is a benefit statement (not a feature). Format as:
```html
<h3>Benefit Title</h3>
<p>One sentence explaining the benefit in practical terms.</p>
```

**Sales Copy:** 3-4 paragraphs for the dark Details section:
- Open with empathy (the problem)
- Agitate (what happens if they don't fix it)
- Introduce the solution (the lead magnet)
- Close with credibility (why CMNDSHFT built this)

**CTA Text:** Action-oriented button text matching the offer.

**Form behavior (critical for GHL integration):**
- Form POSTs to `/api/capture-lead` as JSON: `{ name, email, resource: "SLUG" }`
- URL params `?name=` and `?email=` auto-fill and auto-submit (zero-friction from GHL DMs)
- On submit success: hide form, reveal download link
- On error: still show resource (graceful degradation)

**Replace all `{{PLACEHOLDER}}` markers in the template.**

**Save to:** `~/content-engine/landing-pages/{slug}.html`

### Step 3 — Upload PDF to Google Drive

Upload the generated PDF to Google Drive and set it to "Anyone with the link can view."

**Using the Google Workspace Drive skill:**

1. Upload the PDF file to Google Drive:
   - File: `~/content-engine/handouts/{slug}-guide.pdf`
   - Destination folder: "CMNDSHFT Lead Magnets" (create if it doesn't exist)
   - File name: `{Title} — Free Guide.pdf`

2. Set sharing to "Anyone with the link can view"

3. Get the shareable download link. The direct download URL format is:
   `https://drive.google.com/uc?export=download&id={FILE_ID}`

4. Store the Google Drive URL — this becomes the `{{DOWNLOAD_URL}}` in the landing page.

**If Google Drive MCP/API is unavailable:**
- Save the PDF locally at `~/content-engine/handouts/{slug}-guide.pdf`
- Output instructions: "Upload this PDF to Google Drive manually, set to 'Anyone with the link', and update the DOWNLOAD_URL in the landing page HTML"
- Continue with the pipeline using a placeholder URL

**After getting the Drive URL, update the landing page HTML:**
Replace the `{{DOWNLOAD_URL}}` placeholder in the saved landing page file with the actual Google Drive download URL.

### Step 4 — Deploy Landing Page to Vercel

Deploy the landing page as a static site to Vercel.

**Method 1 — Vercel CLI (preferred):**

```bash
# Create a minimal deployment directory
mkdir -p /tmp/vercel-deploy-{slug}
cp ~/content-engine/landing-pages/{slug}.html /tmp/vercel-deploy-{slug}/index.html

# Deploy to Vercel
cd /tmp/vercel-deploy-{slug}
vercel --yes --name {slug}
```

The `--yes` flag auto-confirms. The `--name` flag sets the project name.

**Method 2 — If Vercel CLI is not installed:**

Output instructions:
```
1. Install Vercel CLI: npm i -g vercel
2. Run: vercel --yes --name {slug}
3. Or drag-and-drop the HTML file at vercel.com/new
```

**After deployment:**
- Record the production URL (e.g., `https://{slug}.vercel.app`)
- This URL goes into the GHL workflow as `{{LANDING_PAGE_URL}}`

### Step 5 — Generate GHL Workflow Config

**Template:** `templates/ghl-workflow.json` (relative to this skill's directory)

Read the GHL workflow template and replace all placeholders:

| Placeholder | Value |
|---|---|
| `{{KEYWORD}}` | The CTA keyword (uppercase) |
| `{{SKILL_NAME}}` | The topic/title of the resource |
| `{{LANDING_PAGE_URL}}` | The Vercel deployment URL from Step 4 |
| `{{BENEFIT_STATEMENT}}` | One sentence describing the core benefit |

**Save to:** `~/content-engine/ghl-workflows/{slug}-workflow.json`

**Also output the human-readable setup guide** from the `setup_guide` section of the JSON, formatted as a numbered checklist the user can follow in GHL.

### Step 6 — Output Summary

After all steps complete, output a summary in this exact format:

```
## Content Funnel Complete

### Assets Generated

| Asset | Location |
|---|---|
| PDF (HTML) | ~/content-engine/handouts/{slug}-guide.html |
| PDF (File) | ~/content-engine/handouts/{slug}-guide.pdf |
| Landing Page | ~/content-engine/landing-pages/{slug}.html |
| GHL Workflow | ~/content-engine/ghl-workflows/{slug}-workflow.json |

### Live URLs

| Asset | URL |
|---|---|
| Landing Page | {vercel-url} |
| PDF Download | {google-drive-url} |

### GHL Setup

Keyword: **{KEYWORD}**
Workflow name: IG Comment → DM → {Skill Name} Lead Magnet

Quick setup:
1. Go to Automation > Workflows > Create Workflow
2. Trigger: Instagram Comment containing "{KEYWORD}"
3. Step 1: Reply on comment — "Sent! Check your DMs..."
4. Step 2: Send DM with landing page link
5. Step 3: Wait 15 minutes
6. Step 4: Send follow-up DM with community invite
7. Publish the workflow

### Next Steps

- [ ] Create the GHL workflow using the config above
- [ ] Post a reel/carousel about {topic}
- [ ] Add "Comment {KEYWORD} for the free guide" to the caption
- [ ] Monitor leads in GHL contact list
```

## Content Voice

- **Direct and practical** — "Here's what this does" not "In today's rapidly evolving landscape..."
- **Builder-to-builder** — assume the reader builds things with AI
- **Accessible to business owners** — don't assume they code, but assume they're smart
- **Specific over vague** — name real tools, give real numbers, describe real workflows
- **"Here's what you can do TODAY" energy** — everything is actionable
- **No fluff paragraphs** — every sentence teaches, proves, or directs

## Branding — CMNDSHFT Only

These elements appear in every asset:
- **Brand:** CMNDSHFT (not CommandShift, not Command Shift)
- **Author:** Christian McLeod
- **Website:** commandshiftai.com
- **Community:** community.commandshiftai.com
- **Tagline:** "AI Skills for Business Owners"
- **Footer:** "Built with Claude Code"
- **No references** to Cooper Simson, AI Shift, Mogano, HIVIZ, or Ansel

## Slug Generation

Used for filenames, Vercel project names, and resource identifiers:
- Lowercase the topic
- Replace spaces with hyphens
- Strip all non-alphanumeric characters (except hyphens)
- Max 50 characters
- Examples:
  - "AI Thumbnail Generator" becomes `ai-thumbnail-generator`
  - "10K Email Agent" becomes `10k-email-agent`
  - "Inbox Zero Automation" becomes `inbox-zero-automation`

## File Output Locations

| Asset | Path |
|---|---|
| PDF (HTML source) | `~/content-engine/handouts/{slug}-guide.html` |
| PDF (rendered) | `~/content-engine/handouts/{slug}-guide.pdf` |
| Landing page | `~/content-engine/landing-pages/{slug}.html` |
| GHL workflow | `~/content-engine/ghl-workflows/{slug}-workflow.json` |
| Vercel deploy staging | `/tmp/vercel-deploy-{slug}/` |

## Error Handling

- **Google Drive unavailable:** Save PDF locally, output manual upload instructions, continue pipeline with placeholder URL
- **Vercel CLI not installed:** Save landing page locally, output manual deploy instructions, continue pipeline
- **Playwright not available for PDF:** Save HTML, output "Open > Cmd+P > Save as PDF" instructions
- **Any step fails:** Complete all other steps, clearly note what failed and how to fix it manually
- **Never block the entire pipeline on a single step failure**

## Example Run

**User:** Build a content funnel for my video about AI thumbnail generation. Keyword: THUMBNAIL. Description: A system that generates scroll-stopping YouTube thumbnails in 30 seconds using Claude and Playwright.

**Pipeline executes:**

1. Generates `~/content-engine/handouts/ai-thumbnail-generator-guide.html` — 4-page PDF covering what the system does, its components, results, and how it works
2. Renders to `~/content-engine/handouts/ai-thumbnail-generator-guide.pdf`
3. Generates `~/content-engine/landing-pages/ai-thumbnail-generator.html` — landing page with "Stop Paying a Designer $150 Per Thumbnail" headline, email capture form, value props, and sales copy
4. Uploads PDF to Google Drive, gets shareable link, updates landing page with download URL
5. Deploys landing page to Vercel at `ai-thumbnail-generator.vercel.app`
6. Generates `~/content-engine/ghl-workflows/ai-thumbnail-generator-workflow.json` with keyword THUMBNAIL and the Vercel URL
7. Outputs complete summary with all URLs and GHL setup checklist
