# Workflow Instructions — Carousel Generator SOP

> **This is your Standard Operating Procedure.**
> Every time a new carousel is requested, execute these steps IN ORDER with zero skips.
> Do not ask for clarification mid-run unless a file is outright missing.

---

## Step 0 — Parse the Prompt

Before opening any file, extract these four facts from the user's request:

| Fact | Where to look |
|---|---|
| **Topic / Campaign name** | The user's prompt |
| **Brand style** | User mentions brand, or defaults to `/references/` |
| **Image mode?** | Does the prompt mention images/photos/visuals? |
| **Number of slides** | Specified in prompt or content file (default: 5) |

---

## Step 1 — Read Brand Style from `/references`

1. List all files in `/references/`.
2. If a JSON brand file exists (e.g., `brand_luxe.json`), parse it for color tokens, font choices, and any layout preferences.
3. If a reference HTML carousel exists, read it and extract the `:root {}` CSS variable block.
4. If `/references/` is empty, use the default token set from `carousel_skills.md § 3.1`.
5. Prepare a `:root {}` override block — this will be injected at the top of the generated CSS.

---

## Step 2 — Determine Image Mode

Answer this question from the parsed prompt:

> **"Does this carousel require images?"**

```
YES → proceed to Step 3a (Image Mode)
NO  → skip to Step 3b (Text-Only Mode)
```

---

## Step 3a — Image Mode: Scan `/images` and Map Paths

1. List every file in `/images/`.
2. Filter for image extensions: `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.gif`.
3. Sort files alphabetically or by the numeric prefix in the filename (e.g., `01_hero.jpg` before `02_product.jpg`).
4. Construct a `slideData` array mapping each slide index to a relative image path:

```javascript
const slideData = [
  { index: 0, image: './images/01_hero.jpg',    alt: 'Descriptive alt text' },
  { index: 1, image: './images/02_feature.jpg', alt: 'Descriptive alt text' },
  // one entry per slide
];
```

5. If there are fewer images than slides, use images cyclically for the remaining slides.
6. If `/images/` is empty but the prompt says images are needed, **stop and notify the user** before continuing.

---

## Step 3b — Text-Only Mode

1. Skip all image mapping.
2. Proceed with Layout Mode 4A (text-only) from `carousel_skills.md`.
3. All visual hierarchy is achieved through typography, color blocks, gradients, and geometric decorations.

---

## Step 4 — Read `carousel_skills.md`

1. Open and read `carousel_skills.md` in full.
2. Identify the correct layout mode (4A or 4B) based on Step 2.
3. Copy the canonical HTML skeleton, CSS blocks, and JS section for use in the generated file.
4. Note any brand-specific overrides from Step 1.

---

## Step 5 — Read Content from `/content`

1. List all files in `/content/`.
2. Identify the relevant content file:
   - If the user specifies a filename, use that file.
   - If there is only one file, use it.
   - If there are multiple, select the one whose name best matches the topic.
3. Parse the content file for:
   - **Slide count** (how many slides to generate)
   - **Per-slide data:** headline, subheadline, body copy, eyebrow tag, stat/callout (if any)
4. Map each slide's content to its corresponding HTML slide block.

### Content File Format (expected structure)

```
SLIDE 1
Eyebrow: [SHORT TAG]
Headline: [PRIMARY HEADLINE]
Body: [2–4 sentences of supporting copy]
Stat: [Optional large number or callout]

SLIDE 2
...
```

---

## Step 6 — Generate `carousel.html`

1. Construct the complete, fully self-contained HTML file:
   - `<head>`: charset, viewport, Google Fonts link, ALL CSS inline
   - `<body>`: `.carousel-wrapper`, `.carousel-track` with all slide divs, `.carousel-dots`
   - `<script>`: Full swipe/keyboard/auto-advance JS from skills doc
2. Apply brand token override as the first block inside `<style>`.
3. Apply the correct slide layout (4A or 4B) for **every slide** consistently.
4. Each slide must be `min-width: 100%` and fully self-contained.
5. Validate that:
   - No slide content overflows its container
   - All image paths (if used) are relative (`./images/...`)
   - JS references correct element IDs
   - Total slide count in HTML matches content file

---

## Step 7 — Create Output Folder & Save Files

1. Determine a **short campaign slug** from the topic (2–4 words, lowercase, hyphens):
   - Example: `"beauty-ad-strategy"` or `"seo-keyword-breakdown"`
2. Create the folder: `/outputs/<campaign-slug>/`
3. Save `carousel.html` into `/outputs/<campaign-slug>/carousel.html`

---

## Step 8 — Screenshot Each Slide via Browser Subagent

Spin up the Browser Subagent with the following instructions:

```
Task: Open the file at [absolute path to carousel.html] in the browser.
For each slide (total: N slides):
  1. Navigate to that slide (click the dot or use arrow key).
  2. Wait for any CSS transitions to fully settle (500ms minimum).
  3. Capture a screenshot of the .carousel-wrapper element at exactly 1080×1350px resolution.
  4. Save the screenshot as /outputs/<campaign-slug>/slide_01.png, slide_02.png, etc.
Return: Confirm all N screenshots were saved and list their file paths.
```

**Screenshot naming convention:**
```
slide_01.png
slide_02.png
...
slide_0N.png
```

---

## Step 9 — Confirm Completion

After the Browser Subagent returns, report:

```
✅ Campaign: <campaign name>
✅ Output folder: /outputs/<campaign-slug>/
✅ carousel.html saved
✅ Slides captured: N / N
✅ Files:
    - outputs/<campaign-slug>/carousel.html
    - outputs/<campaign-slug>/slide_01.png
    - outputs/<campaign-slug>/slide_02.png
    - ...
```

If any step fails, report the exact failure point and file involved.

---

## Error Handling

| Situation | Action |
|---|---|
| `/references/` is empty | Use default brand tokens from `carousel_skills.md` |
| `/images/` empty but image mode requested | STOP — notify user, request images |
| Content file missing | STOP — notify user, provide content file format template |
| Fewer images than slides | Cycle images; note in completion report |
| Screenshot capture fails | Save `carousel.html` anyway; report screenshot failure separately |

---

## Quick Reference Checklist

```
[ ] Prompt parsed (topic, brand, image mode, slide count)
[ ] Brand style loaded from /references/
[ ] Image mode determined
[ ] Image paths mapped (if applicable)
[ ] carousel_skills.md read
[ ] Content file parsed from /content/
[ ] carousel.html generated and validated
[ ] Output folder created: /outputs/<slug>/
[ ] carousel.html saved to output folder
[ ] Browser Subagent launched for screenshots
[ ] All slide PNGs saved to output folder
[ ] Completion confirmed to user
```
