# Mashgin KB Conversion — Claude Plugin Marketplace

Internal Claude Code / Cowork plugins for the Mashgin KB migration project (ServiceNow → HelpKit on Notion).

This repo is a **plugin marketplace**. It currently ships one plugin:

| Plugin | Skills included |
|---|---|
| `mashgin-kb-migration` | `kb-article-reviewer`, `servicenow-to-notion`, `notion-doc-standardizer` |

---

## For teammates: how to install

In Claude Code or Cowork, run:

```
/plugin marketplace add https://github.com/gagepierce-mashgin/KB-Conversion.git
/plugin install mashgin-kb-migration@mashgin-kb-conversion
```

To pull updates later:

```
/plugin marketplace update mashgin-kb-conversion
```

---

## What each skill does

- **`kb-article-reviewer`** — Reviews a HelpKit article against the standardized Article Review Template in the K-Base Articles tracker. Trigger: "review the article on…", "fill out the review for…".
- **`servicenow-to-notion`** — Converts a ServiceNow KB article (e.g. `KB0012345`) into a HelpKit Notion page with full Mashgin formatting. Supports single-article or batch conversion.
- **`notion-doc-standardizer`** — Standardizes/reformats Notion pages to follow the Mashgin doc style guide. Used for setup guides, troubleshooting docs, KB articles, SOPs.

---

## Repo structure

```
KB-Conversion/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest
├── plugins/
│   └── mashgin-kb-migration/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── skills/
│           ├── kb-article-reviewer/SKILL.md
│           ├── servicenow-to-notion/SKILL.md
│           └── notion-doc-standardizer/SKILL.md
└── README.md
```

---

## Maintainers

KB Migration Team: Gage (lead), Caden, Marena, Marissa.

To ship an update, edit the relevant `SKILL.md`, bump the `version` in `plugin.json` and `marketplace.json`, and push to `main`. Team members will see it after `/plugin marketplace update`.
