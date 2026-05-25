---
name: notion-doc-standardizer
description: Standardize and format Notion documentation pages to follow a consistent style guide. Use this skill whenever the user wants to create, reformat, audit, or standardize a Notion page — especially setup guides, troubleshooting docs, knowledge base articles, SOPs, how-to guides, or long multi-step procedural guides. Trigger when the user mentions "format like", "make it consistent", "standardize the page", "documentation style", "match the format of", "KB article", "setup guide", "troubleshooting guide", "long guide", "multi-step guide", or any request to make Notion docs look professional and uniform. Also use when creating new documentation pages from scratch in Notion.
---

# Notion Documentation Standardizer

This skill helps create and reformat Notion pages to follow a consistent, professional documentation style. All articles share one unified structure — the only meaningful variation is whether the article has a video (which becomes a two-column header) and what type of audience is being addressed.

## Before You Start

Gather two things from the user before writing or reformatting content.

### 1. Audience Type

| Audience | Tone | Detail Level | Example Phrasing |
|----------|------|-------------|-------------------|
| **Non-technical** (customers, store staff) | Friendly, plain language, no jargon | Step-by-step with visual references for every action | "Press and hold the red button" |
| **Technical** (field techs, IT support) | Direct, concise, assumes familiarity | Condensed steps, reference images in toggles | "Power cycle the kiosk, verify cams via Advanced > Cams" |
| **Internal team** (support agents, engineers) | Shorthand OK, links to other docs | Bulleted, tips-heavy, escalation paths | "Check cams. If stuck, see Missing Cams guide before proceeding" |

### 2. Do you have a video?

This determines the header layout:
- **Video available** → Two-column header (video left, Overview H2 right)
- **No video** → Standard header (Overview H2 at top with intro callout below)

---

## Page Structure

Every article follows this structure, top to bottom:

```
HEADER
├── With video: <columns> — video left, Overview H2 + description + callout right
└── Without video: Overview H2 → --- → intro callout + description inline

ADDITIONAL SECTIONS (H2, orange, emoji, followed by ---)
└── e.g. "When Should I Do This?", "How to..." — as many as needed

STEPS (H3 blocks inside the How-To section)
├── Step with GIF/image: <columns> block (H3 + instructions left, image right) → ---
└── Step without image: standalone H3 + numbered list + optional callout → ---

TIPS SECTION (H2, orange, 💡 emoji) — optional
└── Bulleted practical advice

TROUBLESHOOTING SECTION (H2, orange, 🛠️ emoji) — optional
└── Issue/Fix pairs → see Troubleshooting Format below

RELATED ARTICLES SECTION (H2, orange, 🔗 emoji) — recommended for cluster pages
└── Bulleted <mention-page> links — see Cross-Linking & Cluster Consistency below

FOOTER CALLOUT (🖐️)
```

---

## Header Patterns

### With Video (two-column header)

Place the video in the left column. Put the first H2 section ("Overview" or equivalent) directly inside the right column — not above the columns block.

```
<columns>
	<column>
		<video src="https://mashgin.wistia.com/medias/XXXX"></video>
	</column>
	<column>
		## 🔌 What is [Topic]? {color="orange"}
		Brief 1–2 sentence explanation of what this article covers.
		- Key point one
		- Key point two
		<callout icon="⏱️" color="gray_bg">
			**Estimated time:** X–Y minutes.
		</callout>
	</column>
</columns>
---
```

After the columns block, continue with a `---` divider and then the next H2 section.

### Without Video (standard header)

Start directly with the Overview H2, followed by a `---` and an intro callout:

```
## 📋 Overview {color="orange"}
---
<callout icon="📄" color="gray_bg">
	This guide explains [what the article covers].
</callout>
Brief description of the feature or process. Include context for when/why a user would need this.
```

---

## Steps

Steps live inside the How-To H2 section. Each step is an H3 — either in a two-column block (if it has a GIF or image) or standalone (if it doesn't).

### Step with GIF or Image (columns layout)

Place the H3 header inside the left column. Follow the whole block with a `---` divider.

```
<columns>
	<column>
		### Step 1.<br><span underline="true">Step Name</span> {color="yellow"}
		1. First action
		2. Second action
		3. Third action
		<callout icon="⚠️" color="gray_bg">
			Optional warning or tip inline.
		</callout>
	</column>
	<column>
		![](gif_or_image_url)
	</column>
</columns>
---
```

### Step without Image (standalone)

Use this when there's no visual for the step. Still follow with `---`.

```
### Step 1.<br><span underline="true">Step Name</span> {color="yellow"}
1. First action
2. Second action
3. Third action
---
```

### Step Header Variants

Two valid syntaxes — pick one and stay consistent within a page:

**Option A** (compact — number and name together):
```
### Step 1.<br><span underline="true">Camera Checks</span> {color="yellow"}
```

**Option B** (split — colored spans for number and name separately):
```
### <span color="yellow">Step 2. <br></span><span color="yellow" underline="true">Required Items</span>
```

---

## Shared Formatting Reference

### Headings

- **H2 (`## `)**: Main sections. Always `{color="orange"}` with an emoji. Always follow with `---`.
  - Example: `## ⚡ How to Power Cycle ⚡ {color="orange"}`
- **H3 (`### `)**: Steps or issue names. Always `{color="yellow"}` with an underlined subtitle.
  - Steps: `### Step 1.<br><span underline="true">Confirm required parts</span> {color="yellow"}`
  - Issues: `### Pattern Not Visible Alerts {color="yellow"}`

### Callout Blocks

Use the `<callout>` tag syntax — do NOT use `::: callout {icon="..."}`:

```
<callout icon="⚠️" color="gray_bg">
	Warning text here.
</callout>

<callout icon="💡" color="gray_bg">
	Tip text here.
</callout>

<callout icon="🚨" color="gray_bg">
	<span color="red">Important:</span> Critical info here.
</callout>
```

### Troubleshooting Format

Each issue is an H3 with Issue/Fix labels. Use brown for Issue, purple for Fix:

```
### Issue Name {color="yellow"}
<span color="brown" underline="true">**Issue:**</span> Description of the problem.
<span color="purple" underline="true">**Troubleshooting Steps:**</span>
1. Fix step one
2. Fix step two
3. Fix step three

<details color="blue">
<summary>Examples / Reference Images</summary>
	<columns>
		<column>
			![](screenshot_url)
		</column>
		<column>
			![](screenshot_url)
		</column>
	</columns>
</details>
```

For non-technical audiences, use `**Troubleshooting Steps:**` as shown. For technical audiences, `**Fix:**` is acceptable shorthand.

### Collapsible Toggles

Use for reference images that support a step but aren't essential to follow it (common for technical audiences):

```
<details color="blue">
<summary>Reference Image: Description</summary>
	![Alt text](image_url)
</details>
```

For non-technical audiences, inline images inside the columns layout are preferred over toggles.

### Columns Layout

```
<columns>
	<column>
		Left content here
	</column>
	<column>
		Right content here
	</column>
</columns>
```

### Footer

End every page with:

```
<callout icon="🖐️" color="gray_bg">
	Need help? Contact support at <span color="green">[**📧 help@mashgin.com**](mailto:help@mashgin.com)</span> or call <span color="green">**(855) 475-0889**</span>
</callout>
```

---

## Cross-Linking & Cluster Consistency

Many HelpKit articles belong to a **cluster** — a group of related pages that share a topic (e.g., Containers, Dotcodes, Price Modes). When standardizing one page, check whether peers exist; cluster work earns big returns on cross-linking and terminology consistency.

### Hub Pages

A "hub" is the overview/concept article for a topic (e.g., "What are Containers?", "What is a dotcode?"). Hubs follow the standard structure but their body is mostly navigation, not steps:

```
## 📋 Examples (or Overview) {color="orange"}    — concept explanation
---
## 🛠️ Setup Guides {color="orange"}              — bulleted <mention-page> links to how-tos
---
## 🔧 Troubleshooting {color="orange"}            — bulleted <mention-page> links to troubleshooters
---
## 🔗 Related Articles {color="orange"}           — supporting articles outside the cluster
---
```

Every spoke article in the cluster should link **back to the hub** in its intro callout: `New to <topic>? Start with <mention-page url="..."/>.`

### Related Articles Section

Add this section to the bottom of every spoke article, just above the footer callout:

```
## 🔗 Related Articles {color="orange"}
---
- <mention-page url="https://www.notion.so/<hub-id>"/>
- <mention-page url="https://www.notion.so/<peer-spoke-id>"/>
- <mention-page url="https://www.notion.so/<related-cluster-id>"/>
---
```

Aim for 3–6 links: the cluster hub, sibling spokes (closest peers), the cluster's troubleshooting article(s), and a small number of supporting articles outside the cluster (e.g., Manage Mode, How to Export a Menu).

### First-Mention Linking

When body text mentions a product concept that has its own dedicated HelpKit article, link the **first mention on the page** and leave subsequent mentions as plain text. Avoid linking the same concept multiple times in one article — that's noise.

Common targets used across Mashgin docs:

| Concept | Dedicated article |
|---|---|
| Manage Mode | https://www.notion.so/3366017eaeb481bbbc41d90390c70386 |
| Containers (concept) | https://www.notion.so/34c6017eaeb481d19d1fe6c66a7a80e3 |
| Dotcodes (concept) | https://www.notion.so/33f6017eaeb4810490f1c50e712f4e06 |
| Price Modes | https://www.notion.so/33e6017eaeb481b99812d7ce1c6e3303 |
| Day Parts | https://www.notion.so/34a6017eaeb4813da16ecfe9e4097c0a |
| How do I export my menu? | https://www.notion.so/3206017eaeb4808bacf9d0a941df1169 |

### Reciprocal Sibling Links

When two articles cover the same goal in different surfaces (e.g., "Assign a dotcode in Creator" vs. "Assign a dotcode on the kiosk"), each should carry a callout in its intro pointing to the other. Use an icon that signals the alternate surface:

```
<callout icon="🖥️" color="gray_bg">
	You can also assign a dotcode in Creator — see <mention-page url="..."/>.
</callout>

<callout icon="📱" color="gray_bg">
	You can also assign a dotcode directly from the kiosk — see <mention-page url="..."/>.
</callout>
```

### Canonical Product Terminology

Standardize on these spellings inside body text. Article titles can keep historic casing, but body copy should match this table:

| Use | Don't use |
|---|---|
| **Manage Mode** | Manager Mode, manager mode, manager menu |
| **dotcode** (lowercase in body) | DotCode, Dotcode (in body — titles can stay) |
| **ArUco** | aruco, Aruco |
| **Sync DB** | sync db, Sync Database |
| **Manager Key card** | Manager Key, manager card |

### Broken Patterns to Hunt and Fix

Pages migrated from ServiceNow or older Notion exports often carry these constructs. Always replace them when you find them.

| Broken pattern | What it actually does | Fix |
|---|---|---|
| `<unknown url="https://www.notion.so/<this-page>#<anchor>" alt="alias"/>` | Renders as nothing — broken self-anchor | Replace with `<mention-page url="..."/>` to a real article, or remove if redundant |
| `<span discussion-urls="discussion://...">text</span>` | Discussion-comment marker — does not render as a clickable link in HelpKit | Replace with a markdown link or `<mention-page>` to a real article |
| `[text](https://www.notion.so/<bare-id>)` to a page ID that no longer resolves | Stale link — silently breaks when the source page moves or is deleted | Search HelpKit for the current article and replace with `<mention-page url="..."/>` |
| `[Image — replace with screenshot of…]` placeholder text inside `<details>` toggles | Article shipped without the actual screenshot | Either capture the screenshot or note as a TODO before recommending Approve |
| `<video src="file://%7B...%22attachment...%22...%7D">...</video>` (local file:// attachment URL) | Video will not play in HelpKit | Replace with a Wistia, Loom, or YouTube URL — flag as a blocker |

---

## Audience Adaptation Rules

### Non-Technical Users
- Every step gets an image or GIF — use the columns layout
- Spell out every action in full
- Include default values inline (passcodes, settings)
- Add callouts for common mistakes
- Troubleshooting: 3–4 most common issues only

### Technical Users
- Put reference images in collapsible `<details>` toggles (keeps page scannable)
- Condense steps — combine related actions
- Bold for key navigation paths: **Manage Mode > Advanced > Cams** (use **Manage Mode**, not "Manager Mode" — see Canonical Product Terminology above)
- Abbreviate where unambiguous ("Power cycle" not "Turn off then turn back on")
- Full troubleshooting matrix with escalation paths

### Internal Team
- Shortest possible — bullets over paragraphs
- Link to other internal docs instead of duplicating
- Tips for guiding customers remotely
- Escalation contacts and case creation guidance

---

## Workflow

1. **Ask** audience type and whether a video is available
2. **Fetch** source content (from Notion, ServiceNow, or user-provided text)
3. **Fetch** any reference page the user points to (to match its specific style)
4. **Identify the cluster** — does this article have peers (a hub, sibling spokes, troubleshooting)? If yes, plan cross-links and a Related Articles section
5. **Draft** the page using the structure and formatting above
6. **Create or update** the Notion page using Notion MCP tools
7. **Review** with the user — offer to adjust verbosity, add/remove images, or change audience level

---

## Checklist (Run Before Finalizing)

- [ ] Page has an icon emoji that matches the topic
- [ ] Header: video uses two-column layout (video left, H2 right); no video opens with H2 Overview directly
- [ ] All H2s are orange with an emoji, followed by `---`
- [ ] All H3 step headers use yellow color with `<br><span underline="true">` subtitle
- [ ] Steps with GIFs/images are in `<columns>` blocks with H3 inside the left column
- [ ] Steps without visuals are standalone H3 blocks
- [ ] Callout blocks use `<callout icon="..." color="...">` syntax (never `:::`)
- [ ] Issue/Fix labels use brown/purple coloring
- [ ] Reference images in `<details>` toggles (technical) or inline columns (non-technical)
- [ ] Footer callout with contact info is present
- [ ] No walls of text — every step is concise
- [ ] Tone matches the selected audience type
- [ ] No TOC block anywhere — HelpKit handles navigation automatically
- [ ] If part of a cluster: intro callout links to the cluster hub article and a 🔗 Related Articles section is added before the footer
- [ ] First-mention of canonical product terms (Manage Mode, dotcode, Containers, Day Parts) is linked to its dedicated article
- [ ] No `<unknown>` link blocks, `<span discussion-urls>` markers, or stale hardcoded notion.so URLs remain
- [ ] Sibling articles (same goal in different surfaces — e.g., Creator vs. kiosk) cross-link to each other in their intro callouts
- [ ] Body copy uses canonical spellings: Manage Mode, dotcode (lowercase in body), ArUco, Sync DB
