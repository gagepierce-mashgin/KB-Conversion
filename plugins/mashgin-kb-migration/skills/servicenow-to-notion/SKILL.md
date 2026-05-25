---
name: servicenow-to-notion
description: Convert ServiceNow knowledge base articles into HelpKit Notion pages with full Mashgin doc formatting. Use this skill whenever the user wants to migrate, convert, port, or move articles from ServiceNow to Notion, or mentions "ServiceNow to Notion", "KB migration", "convert KB article", "port to HelpKit", "migrate knowledge base", "move SN article to Notion", "add to HelpKit", or any variation of moving content from the ServiceNow support knowledge base into the customer-facing HelpKit documentation site. Also trigger when the user says "convert this article", "bring this over to Notion", or references a ServiceNow KB article number (e.g. KB0012345) alongside any intent to publish it. Supports both single-article and batch conversions.
---

# ServiceNow → HelpKit Notion Converter

This skill migrates knowledge base articles from ServiceNow into Mashgin's HelpKit Notion documentation site. It handles locating the source article, mapping it to the right Notion category, reformatting it in Mashgin's standard doc style, and creating the page in the correct sub-collection — ready for HelpKit to sync and publish.

---

## HelpKit Structure Reference

The HelpKit knowledge base lives in Notion under the root page `8a76017e-aeb4-822e-8bee-01e116d10430`.

### Category Pages & Their Article Sub-Collections

Each category page in HelpKit contains an inline database where individual articles live. Use the **data_source_id** when creating pages.

| HelpKit Category | Category Page ID | Note |
|---|---|---|
| 🔗 Kiosk | `c966017e-aeb4-8328-ae3d-016a414449a3` | **6 sub-collections — choose by topic, see Kiosk table below** |
| 🍎 Creator | `7e16017e-aeb4-8388-a645-814f4c12cb18` | **8 sub-collections — choose by topic, see Creator table below** |
| ☁️ Cloud | `e946017e-aeb4-83f5-9b33-817fdcd0239a` | Single sub-collection at `6b66017e-aeb4-837a-88b0-07ec3693a8a8` |
| Byte | *(search Notion if needed)* | *(fetch category page to retrieve)* |

> **DO NOT use `24d6017e-aeb4-821a-a2dc-8711397ecf76`** — that's an orphaned "Your Sub Collection Title" placeholder data source that exists in the workspace but is NOT referenced by the Kiosk category page. Articles created there don't appear on the live HelpKit site.
>
> **DO NOT default to `6da6017e-aeb4-827a-b72c-07749f549a01`** for Creator — current Creator articles do not live there. Always pick the topic-appropriate sub-collection from the Creator table below.

#### Kiosk Sub-Collections (pick the topic that fits)

| Sub-Collection | data_source_id | Examples of what goes here |
|---|---|---|
| 🚀 Getting Started | `9ca3a95b-d8de-4562-a936-488a2149cd5d` | "What is X?" overviews, kiosk basics, manage mode access, best practices |
| 🔩 Hardware & Accessories | `eba9dfbc-69c0-4665-8967-9946a7165433` | Install guides (scale, light pole, etc.), hardware compatibility, signage, disassembly, visual standards |
| 🧹 Maintenance | `9213ef83-446e-4832-b536-211b90e42797` | Calibration, cleaning, camera care, regular upkeep tasks like loading printer paper |
| 📋 Items & Operations | `5f81dd24-452a-4bec-b30c-8f963d2a3782` | Refunds, dotcodes, adding items, operational kiosk-side tasks |
| 🚨 Alerts | `75cb0226-1b61-437a-a54b-9d26fdc5d2c1` | "How do I resolve a [X] alert?" articles, alert explainers, network test guides |
| 🔧 Troubleshooting | `35f59471-8267-4db8-8ae8-6d098d8e8606` | "Why is X happening?" diagnostics, "Why isn't X working?" articles, power cycle, reseat-cable fixes outside of alert flow |

#### Creator Sub-Collections (pick the topic that fits)

| Sub-Collection | data_source_id | Examples of what goes here |
|---|---|---|
| 📖 Getting Started | `da188604-a9ff-49bf-94ed-55a34ac490bf` | Creator overviews, intros, "What is Creator?" articles |
| 🏛️ Stations | `d8fbe1ac-74c7-4a04-8962-c8d41c943d3b` | Station setup, station management, station-level configuration |
| 🍽️ Items | `506814fa-dfce-4b70-a7e6-e835d01c7c71` | Item creation, editing, organization, item-level metadata |
| 🏷️ Labels & Dotcodes | `b016b537-6955-478c-a785-b01bab6401a5` | Label printing, dotcode setup, label management |
| 🗂️ Tags | `935c544c-8eac-4894-b20b-6623b07720eb` | Tag creation, tag application, tag management |
| 🗓️ Day Parts | `9830d08e-01de-4ce8-b439-601c3491836d` | Day part scheduling, time-based menu changes |
| 💸 Discounts, Fees, and Taxes | `0753c2df-50a0-4779-a420-d5c165f09e3a` | Discount setup, fee configuration, tax management |
| ⚙️ Settings | `49d30311-128a-460c-85c9-268cbba0105e` | Mobile Ordering location settings, location selection, receipt logo, general Creator settings |

> If the Byte collection doesn't exist yet in HelpKit, let the user know — they may need to create it first, or place the article in Kiosk temporarily.

### ServiceNow Knowledge Base → HelpKit Category Mapping

| ServiceNow Knowledge Base | HelpKit Category |
|---|---|
| Self Checkout Kiosks | 🔗 Kiosk |
| Cloud Reporting | ☁️ Cloud |
| Creator Menu Management | 🍎 Creator |
| Power Counter | Byte |
| Payments & Integrations | 🔗 Kiosk *(default — confirm with user if ambiguous)* |

For any knowledge base not in this table, ask the user which HelpKit category to use.

### Article Sub-Collection Properties

When creating an article page, set these properties:

| Property | Type | Value |
|---|---|---|
| `Article Title` | title | The article name |
| `Article Description` | text | 1–2 sentence plain-text summary |
| `date:Last Updated:start` | date (ISO 8601) | Today's date |
| `Published` | checkbox | `__NO__` |
| `Suggested` | checkbox | `__NO__` (unless user requests otherwise) |

---

## Workflow

### Step 1 — Identify the Source Article(s)

Accept whichever identifier the user provides:

**By article title or topic:** Use `list_articles` with the `query` parameter to search ServiceNow. Show the user the top 3–5 matches and confirm which to convert before proceeding. Narrow with the `knowledge_base` filter if results are too broad.

**By ServiceNow article ID:** Use `get_article` with the article ID directly (e.g. `005fd6232b493290711afba6b891bfac`).

**Batch mode:** If the user gives multiple articles (or asks to convert an entire knowledge base category), first fetch each article from ServiceNow to confirm the actual `knowledge_base` field, then present the full list to the user with the mapped HelpKit categories for confirmation before starting any conversions. This prevents misrouting — the search query title doesn't always match the actual KB. Process them one at a time and report progress as you go.

---

### Step 2 — Fetch the Full Article Content

Use `get_article` to pull the complete article. The `text` field will be HTML. Before converting, note:

- **Images** are referenced as `/sys_attachment.do?sys_id=...` — these are internal ServiceNow URLs that won't render in Notion. Replace each image tag with a labeled toggle placeholder (see format below). Note how many images need replacement in your final summary.
- **Cross-links to other ServiceNow articles** — any `<a href="...mashgin.service-now.com/kb/...">` link must NOT be carried over as-is. **First, read `~/Documents/Claude/Projects/NotionKbase/helpkit-article-index.md`** — it has a pre-built title → Notion URL index for all 14 HelpKit sub-collections (6 Kiosk + 8 Creator) and avoids a live `notion-search` for already-indexed articles. If the article isn't in the index, fall back to searching the appropriate HelpKit sub-collection in Notion. Replace the ServiceNow link with the matched HelpKit Notion URL. If no matching HelpKit article exists yet, replace the link text with plain text and leave a `<!-- TODO: link to HelpKit article once created -->` comment.
- **Inline styles** (`style="font-size: 12pt;"`, etc.) should be stripped — Notion handles formatting.
- `&nbsp;` → space or remove entirely.

---

### Step 3 — Determine the Notion Destination

**Always confirm the KB from the fetched article data.** The `knowledge_base` field returned by `get_article` is the authoritative source — never assume the KB from the title or a search query. This is especially important in batch mode where a search might return an article from an unexpected knowledge base.

Use the mapping table above to identify the correct HelpKit category. If the destination sub-collection ID isn't cached in this skill and needs to be looked up, fetch the category page:

```
notion-fetch(<category_page_id>)
```

Then extract the `data-source-url` value from the `<database ... data-source-url="collection://...">` block in the page content. That collection ID is the `data_source_id` for creating the article.

---

### Step 4 — Convert the Content to Notion Format

Reformat the ServiceNow HTML into Notion-flavored Markdown following Mashgin's documentation standard. The **default audience is technical** (field techs, IT support) since HelpKit is used by operators and support staff — be direct and concise, bold key navigation paths, and put images in toggles rather than inline.

#### Target Page Structure

```
OVERVIEW (H2, orange, 📋) — first thing on the page, NO header block above it
├── 1–3 sentence explanation of what this article covers
└── "When should I do this?" context (if applicable)

STEPS (H3, yellow, with underlined subtitle) — sit directly under Overview, NO intermediate H2
├── Step 1 instruction text
├── Reference image in a blue toggle
├── Step 2…
└── Step N…

TIPS (H2, orange, 💡) — include if source has notes or tips

TROUBLESHOOTING (H2, orange, 🛠️) — include if source has troubleshooting content

RELEVANT ARTICLES (H2, orange, 🔗) — required on every article
└── 2–4 mention-page links to genuinely related HelpKit pages

FOOTER
└── Support contact callout
```

**Critical structure rules — confirmed from real reviews:**

1. **No two-column header callout block at the top.** Earlier versions of this skill emitted a `<columns>` block with a left "what this guide covers" callout and a right "add a screenshot here" placeholder. Both were redundant — the Overview paragraph already does the framing, and an empty screenshot placeholder is just clutter. Drop it. If the source has a header video/image, embed it directly inside the relevant step (or just above the first step), not as a top-of-page callout block.
2. **No intermediate "How-To / Steps" H2 between Overview and Step 1.** Steps live directly under Overview as H3s. Do not introduce a `## 🛠️ How to <X>` section header — it duplicates the Overview's framing.
3. **Always include a `## 🔗 Relevant Articles` section before the footer**, even on short articles. Curate 2–4 *genuinely* related HelpKit pages — sibling topics, prerequisites, follow-ups, troubleshooting cousins. Don't dump every article from the same conversion batch; relatedness has to be earned.

#### Formatting Patterns

**H2 sections** (orange, with emoji, followed by `---`):
```
## 📋 Overview {color="orange"}
---
```

**H3 steps** (yellow, underlined subtitle):
```
### Step 1. <br><span underline="true">Install the base</span> {color="yellow"}
```

**Relevant Articles section** (required, sits between Troubleshooting/Tips and the footer):
```
## 🔗 Relevant Articles {color="orange"}
---

- <mention-page url="https://www.notion.so/<helpkit_page_id>"/>
- <mention-page url="https://www.notion.so/<helpkit_page_id>"/>
- <mention-page url="https://www.notion.so/<helpkit_page_id>"/>
```

Use bare `<mention-page>` tags (not Markdown links) so Notion renders them as the rich page-mention pill with the page's icon. Aim for 2–4 entries. Search the relevant HelpKit sub-collection to find the canonical Notion URL for each linked article — never link to a tracker entry or a ServiceNow URL.

**Image placeholder toggle:**
```
<details color="blue">
<summary>Reference Image: [brief description of what the image shows]</summary>
[Image — replace with updated screenshot from ServiceNow or a new capture]
</details>
```

**Callout blocks** — use `<callout>` tag syntax, NOT `:::` block syntax. This matches the `notion-doc-standardizer` skill and is what HelpKit renders correctly.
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

**Footer callout (required on every article):**
```
<callout icon="🖐️" color="gray_bg">
    Need help? Contact support at <span color="green">[**📧 help@mashgin.com**](mailto:help@mashgin.com)</span> or call <span color="green">**(855) 475-0889**</span>
</callout>
```

#### HTML to Notion Conversion Rules

| HTML | Notion Markdown |
|---|---|
| `<p>` | Paragraph (blank line between) |
| `<ol><li>` | `1.` numbered list |
| `<ul><li>` | `-` bulleted list |
| `<strong>` or `<b>` | `**bold**` |
| `<em>` or `<i>` | `*italic*` |
| `<a href="url">text</a>` | `[text](url)` — **but if `url` is a `mashgin.service-now.com` link, find the matching HelpKit Notion page and use that URL instead. Never carry over ServiceNow article URLs.** |
| `<img ...>` | Toggle placeholder (see above) |
| `&nbsp;` | space or remove |
| `<span style="...">text</span>` | `text` (strip the span) |
| `<br>` | new line or paragraph break |

---

### Step 5 — Create the Notion Page

Use `notion-create-pages` with `data_source_id` as the parent:

```
parent: {
  type: "data_source_id",
  data_source_id: "<sub_collection_id>"
}
pages: [{
  properties: {
    "Article Title": "<title from ServiceNow>",
    "Article Description": "<1–2 sentence plain-text summary>",
    "date:Last Updated:start": "<today YYYY-MM-DD>",
    "Published": "__NO__",
    "Suggested": "__NO__"
  },
  content: "<converted Notion markdown>",
  icon: "<relevant emoji matching the topic>"
}]
```

Choose the icon emoji based on the article topic (e.g., 🔌 for power/cabling, 🌐 for network, 📸 for camera, ⚖️ for scale, 💡 for general tips).

---

### Step 6 — Summarize and Close Out

After creating the page, tell the user:

- ✅ Article title and which HelpKit category it landed in
- 🔗 Direct Notion URL to the new page
- 📸 How many image placeholders were left (and a note to replace them)
- 🔁 **Reminder:** Hit **Sync Now** in the HelpKit dashboard at [helpkit.so/app](https://www.helpkit.so/app) to publish the article to the live help center

**For batch conversions**, end with a summary table:

```
| # | Article | Category | Status |
|---|---|---|---|
| 1 | How do I power cycle? | 🔗 Kiosk | ✅ Created — 2 images to replace |
| 2 | Cash Rounding Guide | ❓ Unclear destination | ⚠️ Needs category confirmation |
```

---

## Pre-Flight Checklist

Before finishing any conversion, verify:

- [ ] Article landed in the correct HelpKit sub-collection
- [ ] `Article Title` set (matches or improves on ServiceNow original)
- [ ] `Article Description` filled in (not blank)
- [ ] `Published` = `__NO__` (left unpublished for manual review before going live)
- [ ] Content follows Mashgin format: orange H2s, yellow H3s, footer callout
- [ ] **Page opens with `## 📋 Overview` — no two-column header callout block above it**
- [ ] **No intermediate "How-To / Steps" H2 between Overview and Step 1** — steps are H3s directly under Overview
- [ ] **`## 🔗 Relevant Articles` section present before the footer** with 2–4 curated `<mention-page>` links to related HelpKit pages
- [ ] Image placeholder toggles included for every ServiceNow image
- [ ] **No ServiceNow article URLs in the content** — all cross-links must point to HelpKit Notion pages (search the relevant sub-collection to find the matching article URL)
- [ ] User reminded to sync HelpKit dashboard
