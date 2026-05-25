---
name: kb-article-reviewer
description: Review Mashgin HelpKit knowledge base articles using the standardized Article Review Template in the K-Base Articles tracker. Use this skill whenever the user asks to review a KB article, fill out a review, check an article, complete the review checklist, or review a page in the knowledge base. Also trigger when the user says "review [article name]", "fill out the review for", "check the article on", or "do a review of". This skill knows where the review template lives, how to find the real HelpKit article, and how to evaluate and fill in every section of the checklist based on what's actually in the article.
---

# KB Article Reviewer

This skill reviews a HelpKit knowledge base article by filling out the **Article Review Template** on its corresponding tracker row in the **K-Base Articles** Notion database.

---

## Key Locations (Hardcoded)

| Resource | Notion ID / URL |
|---|---|
| K-Base Articles tracker database | `3166017e-aeb4-801e-b740-fb3c3665f924` |
| Tracker data source (collection) | `collection://3166017e-aeb4-80c5-9d98-000bf8d3e580` |
| HelpKit KB database | `9bc6017e-aeb4-8350-9f5b-01946e01ca4d` |
| HelpKit KB data source | `collection://6da6017e-aeb4-827a-b72c-07749f549a01` |
| Article Review Template (master) | `33c6017e-aeb4-81a5-82ee-de22764a9077` |

---

## Workflow

### Step 1 — Find the Tracker Row

Search the K-Base Articles tracker for the article by name:

```
notion-search(
  query: "<article name>",
  data_source_url: "collection://3166017e-aeb4-80c5-9d98-000bf8d3e580"
)
```

- Identify the tracker row (it will be a database page in K-Base Articles)
- Note its page ID — this is where the review will be written
- Note the `Article ID/Link` property (usually a KB number like KB0010839 or a linked HelpKit page)

### Step 2 — Find the Real HelpKit Article

The tracker row is **not** the article. The actual content lives in HelpKit. Find it one of three ways (in order of preference):

**Option A — Linked page on the tracker row (fastest):** If `Article ID/Link` contains a linked Notion page → fetch that page directly.

**Option B — Article index file (fast, no live search):** Read `~/Documents/Claude/Projects/NotionKbase/helpkit-article-index.md` — it has every HelpKit article title mapped to its Notion URL across all 14 sub-collections (6 Kiosk + 8 Creator). Look up the title and use that URL.

**Option C — Live Notion search (fallback):** If the article isn't in the index, search across all relevant sub-collections. The HelpKit collection `6da6017e-aeb4-827a-b72c-07749f549a01` listed in Key Locations only covers a single placeholder — current articles live across 14 topic-specific sub-collections. Search by article name without restricting `data_source_url`, then filter results to ones under the HelpKit root page (`8a76017e-aeb4-822e-8bee-01e116d10430`).

```
notion-search(
  query: "<article name>"
)
```

Pick the result that matches most closely. There may be multiple versions (old vs. new) — prefer the one with the most complete content and a `Published` or recently updated status.

Fetch the full article content:
```
notion-fetch(id: "<helpkit_page_id>")
```

### Step 3 — Read the Tracker Row's Current Content

Fetch the tracker row to see its current review state:
```
notion-fetch(id: "<tracker_row_id>")
```

This confirms the review template is already present (it should be — the template is applied when articles are added). If the page is blank or missing the checklist, apply the master template:
```
notion-update-page(
  command: "apply_template",
  page_id: "<tracker_row_id>",
  template_id: "33c6017e-aeb4-81a5-82ee-de22764a9077"
)
```

### Step 4 — Evaluate the Article

Read the HelpKit article carefully and assess each section below. Use `[x]` for pass, `[ ]` for fail, and write specific notes for anything that fails or needs attention.

---

## Evaluation Criteria

### 🏗️ Page Structure & Layout

**Header Block**
- Does the intro callout explain what the article covers?
- Is there a video or image in the header?

**Section Organization**
- Are sections separated by dividers (`---`) after each H2?
- Do all major sections use H2 headings with an emoji?
- Do steps use H3 headings, numbered clearly?
- Does the section order make logical sense? (Overview → Steps → Tips → Troubleshooting → Footer)

---

### 📝 Content Quality

**Overview / Introduction**
- Does it explain what the article is about in plain language?
- Does it explain when or why a user would need this?
- Is there unnecessary filler text or bloat?

**Step-by-Step Instructions**
- Are steps numbered and in the correct order?
- Does each step cover one distinct action?
- Are instructions clear enough to follow without prior knowledge?
- Are any steps missing or skipped?

**Accuracy**
- Is the information technically correct and up to date?
- Does it conflict with any other known articles or guides?
- Do any values, settings, or options mentioned still exist in the product?

> **Note on accuracy:** Flag anything that looks outdated or suspicious. You won't be able to verify product UI state directly, but you can note inconsistencies with other reviewed articles or obvious stale references.

---

### 🖼️ Visual Content

**Images & GIFs**
- Does each major step have a supporting image or GIF?
- Are the visuals clear and relevant?
- Are there any broken image links or missing media?

**Video**
- If a video is included, does it appear to be properly embedded (Wistia or YouTube URL)?
- **Red flag:** Local `file://` attachment URLs will NOT work in HelpKit. Flag these as blockers.

---

### 🔗 Links & References

**Internal Links**
- Do links to other articles use proper Notion page mentions or valid URLs?
- Are there any `<unknown>` link blocks? These are broken and must be fixed before publishing.

**External Links**
- Do external links (Avery, cloud.mashgin.com, third-party tools) appear valid?
- Note any links that should be verified live before publishing.

---

### 🛠️ Troubleshooting Section

*(Skip this section if no troubleshooting section exists — note its absence instead)*

- Does it cover the most common issues a user would encounter?
- Does each issue use the **Issue / Fix** format with brown Issue label and purple Fix label?
- Are the fix steps actionable and specific?
- Is the section appropriately sized (not overwhelming)?

---

### 🎨 Formatting & Style

**Headings & Colors**
- Are H2 headings orange with an emoji?
- Are H3 step headings yellow and underlined?
- Is heading style consistent throughout?

**Callout Blocks**
- Are callout blocks used for warnings, tips, and important notes?
- Are callout icons appropriate? (⚠️ warning, 💡 tip, 🚨 critical, ℹ️ info)

**Tone & Language**
- Does the language match the intended audience (customer-friendly vs. technical)?
- Is jargon explained when used?
- Are steps written in active voice?

**Footer**
- Is the standard footer callout present at the bottom?
- Does it include `help@mashgin.com` and `(855) 475-0889`?

---

### ✅ Overall Assessment

Write a 2–4 sentence summary of the article's quality. Be specific about what works well and what needs to change.

Choose a final recommendation:
- **Approve** — Ready to publish as-is
- **Approve with minor edits** — Small fixes needed, no re-review required
- **Revise & Re-review** — Significant changes needed, send back
- **Do not publish** — Major issues, missing content, or inaccurate information

If recommending edits, list specific action items numbered clearly.

---

## Step 5 — Write the Filled Review to the Tracker Row

Use `replace_content` to write the completed checklist to the tracker row page.

Structure the content exactly as the template, with:
- `[x]` for items that pass
- `[ ]` for items that fail
- Specific notes replacing the placeholder italic text in each Notes field
- A completed Summary and Final Recommendation with the correct box checked

Also include the HelpKit article link callout at the top (carry it over from the existing content):
```
<callout icon="🔗" color="gray_bg">
    <mention-page url="<helpkit_page_url>"/>
</callout>
```

### Step 6 — Update the Tracker Properties

After writing the review, update the tracker row properties. **`Selected` must always be set to `__YES__`** on every tracker row update — the Project Dashboard, Active Articles board, and most "what are we working on" views filter on `Selected = true`, and rows without it become invisible to the team's daily views.

```
notion-update-page(
  command: "update_properties",
  page_id: "<tracker_row_id>",
  properties: {
    "Status": "Completed",
    "Article Review Complete": "__YES__",
    "Selected": "__YES__"
  }
)
```

Only mark `Status` as `Completed` if the final recommendation is **Approve** or **Approve with minor edits**. If the recommendation is **Revise & Re-review** or **Do not publish**, leave the Status as-is and only check `Article Review Complete` (and still set `Selected = __YES__`) to indicate the review was done.

**If updating a person-type property** (e.g., `"Assigned to "` — note the trailing space, match the schema exactly), pass a JSON-encoded array of bare UUIDs, not the `<mention-user>` wrapper that `notion-fetch` returns:
- ✅ Works: `"Assigned to ": "[\"393bf454-c018-4104-818d-697a193d691d\"]"`
- ❌ Fails: `"Assigned to ": "[\"<mention-user url=\\\"user://393bf454-...\\\"></mention-user>\"]"`

---

## Output to User

After completing the review, give the user a brief summary:
1. The final recommendation (and why)
2. Any blockers (things that must be fixed before publishing)
3. Any minor improvements (nice-to-haves)

Keep it short — the full detail is in the Notion page.

---

## Common Failure Patterns to Watch For

| Issue | Severity |
|---|---|
| Videos stored as `file://` attachment URLs | 🚨 Blocker — won't work in HelpKit |
| Broken `<unknown>` link blocks | 🚨 Blocker — must be resolved |
| Empty right column in header | ⚠️ Minor — add image or video |
| No troubleshooting section for a how-to article | ⚠️ Consider adding |
| Footer missing contact info | ⚠️ Minor |
| Steps not in columns layout | ⚠️ Style inconsistency |
| Incorrect heading colors (not orange/yellow) | ⚠️ Style inconsistency |
| Article not published in HelpKit | ℹ️ Note only — may be intentional |
