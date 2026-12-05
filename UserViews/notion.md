# 🧱 Notion as a Document Collection

*Checked against official sources on 2026-12-05. Tags **[Fact]**, **[Opinion]**, **[Tested]** and **[Unverified]** are explained in the folder [`README.md`](README.md).*

**Notion** keeps everything as *blocks* (paragraphs, lists, tables, embeds) inside pages, and pages inside pages. Databases are pages whose rows are pages. It is an editor, a wiki and a lightweight database in one, and it runs in the cloud. The general comparison is in [`Doc/documentcollectionformat.md`](../Doc/documentcollectionformat.md#3-notionso); this page adds the details that matter once your collection grows.

---

## 👍 What it does well

- **[Fact]** Pages, subpages and databases live in one interface. [Notion pricing](https://www.notion.com/pricing)
- **[Tested]** A page can be published at a public `notion.site` address; the Laegna workspace is shared that way.
- **[Fact]** Notion offers an MCP connection, so an AI assistant that supports the Model Context Protocol can search the workspace, create and edit pages and work with databases. [Notion MCP docs](https://developers.notion.com/docs/mcp)
- **[Opinion]** Fast to start and pleasant for people who do not want to touch files. Databases (tags, status, owner columns) are easier here than in a folder of Markdown.

## 📤 Exporting your data on a free account

This is the worry that started this page, so here is what Notion's own documentation says. [Export your content](https://www.notion.com/help/export-your-content), [Back up your data](https://www.notion.com/help/back-up-your-data)

- **[Fact]** Any page can be exported as **Markdown & CSV**; with *Include subpages* on, you get the pages below it as separate files. Database pages become a CSV file plus Markdown files for the rows.
- **[Fact]** A workspace owner can use **Settings → General → Export all workspace content** (HTML, Markdown, CSV). The download link arrives by email and expires after 7 days; the help page says large exports can take up to 30 hours.
- **[Fact]** Callout blocks export as HTML because Markdown has no equivalent. Only the current or default database view can be exported, not all views. You cannot re-upload an export to recreate the workspace exactly.
- **[Fact]** Exporting subpages as PDF needs a Business or Enterprise plan; Notion says the workspace-wide PDF export is being removed during 2026.
- **[Unverified]** It is unclear whether every plan, including Free, gets *Export all workspace content*: the help pages describe it without a plan restriction and the pricing table appears to list it for all plans, but check the button in your own account before relying on it.
- **[Tested]** Real exports carry an ID in every file name. In [`ObsidianLaegna31122025`](https://github.com/tambetvali/ObsidianLaegna31122025) the files are named like `Laegna 1a575bfc115480a38129e9a9787ab565.md`, and the same 32-character ID appears in the public Notion URL. Plan for a rename script if you want clean names.

**[Opinion]** Export on the free plan is possible but clumsy: slow, by email, with renamed files and some formatting lost. Treat Notion as a good editor and Markdown export as a periodic backup, not as proof you can leave in an afternoon.

## 🤖 How AI tools reach the content

- **MCP / API (best fidelity).** The assistant works on live pages. It needs an MCP-capable client and your permission on the workspace.
- **Export to Markdown.** This gives you plain files any tool can read; the content is a snapshot.
- **Pasting a public link.** **[Tested]** on 2026-12-05, a plain HTTP request to the public Notion page `assorted-canopy-961.notion.site/Laegna-…` returned only "JavaScript must be enabled". Some link-reading chat tools run JavaScript and will see the page; others will not. If your readers depend on link reading, publish a server-rendered copy as well (see [`notaku.md`](notaku.md)).
- **Notion AI inside Notion.** **[Fact]** Free and Plus show a limited trial; per-seat credits start at Business. [Notion pricing](https://www.notion.com/pricing)

## 🚪 Moving to Markdown folders

**[Fact]** Obsidian's *Importer* plugin can read Notion either through your account (needs a Notion integration token; databases become Obsidian Bases) or from Notion's `.zip` export (no databases kept). [Obsidian: Import from Notion](https://help.obsidian.md/import/notion)

## ⚠️ Things that hurt

- **[Fact]** Free plan: uploaded files are limited to 5 MB each, and the number of blocks in a Free workspace is limited. [Notion pricing](https://www.notion.com/pricing)
- **[Opinion]** Your structure lives inside one vendor's data model. An export stays portable Markdown only as long as you avoid features that need HTML or database views.

## 📝 Author's note

I use Notion for working notes and give agents access through MCP; the long-lived "source of truth" for anything that matters stays in Git as Markdown. That split is a personal habit, not a rule.

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
