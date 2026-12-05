# 🧑‍💻 User Views — Document Collection Systems, Described From the Inside

This folder holds short, practical overviews of the systems people use to build document collections, written as a **user** of the system would describe them: what it feels like, what it does well, where it hurts, and how you get your files out again.

It adds detail to [`Doc/documentcollectionformat.md`](../Doc/documentcollectionformat.md), which compares VSCode, Obsidian and Notion at a high level. Nothing in that file is replaced.

> **How these texts were made:** drafted with AI assistance, then read, checked against the official documentation and edited by Alvar Laigna. Facts carry a source link and a "checked" date. Opinions are marked as opinions.

---

## 📚 Files

| File | What it covers |
|---|---|
| [`notion.md`](notion.md) | Notion as a document collection: strengths, what exporting really involves on a free account, how AI tools reach the content. |
| [`notaku.md`](notaku.md) | Notaku: turning a Notion workspace into a public website. What it adds, what it costs, what it does not change. |
| [`githubmarkdown.md`](githubmarkdown.md) | GitHub + Markdown, and GitHub + VSCode + Markdown: the plain-files approach, and how a group can work on it together. |
| [`collectionsforllms.md`](collectionsforllms.md) | System-independent habits that make any collection easier for AI tools to use: structure, metadata, links, AGENTS.md, llms.txt, MCP, versioning, leaving a system. |
| [`adjacenttools.md`](adjacenttools.md) | Three tools next to the collection: ComfyUI (images), n8n (automation), Neo4j LLM Knowledge Graph Builder (turn documents into a graph). |

**Obsidian** already has its section in [`Doc/documentcollectionformat.md`](../Doc/documentcollectionformat.md#2-obsidian) and in [`ChatWithDocs/integral.md`](../ChatWithDocs/integral.md), so it is linked here and not rewritten. A first-hand "Obsidian from the user's side" page would fit this folder well; it is best written by someone who uses it daily.

---

## 🧭 Quick comparison

*(Short and simplified; details and sources are in the files above. The first three columns are facts as checked on 2026-12-05, the "Good for" column is opinion.)*

| System | Where the content lives | Getting it out | Good for |
|---|---|---|---|
| GitHub + Markdown | Plain `.md` files in a git repository | Already files; `git clone` is the export | Long-lived collections, many contributors, full history |
| Obsidian | Plain `.md` files in a local folder | Already files | One person's connected notes |
| Notion | Cloud workspace of blocks and databases | Markdown + CSV export, with caveats ([`notion.md`](notion.md)) | Quick editing, databases, mixed teams |
| Notaku | A website generated from Notion pages; content stays in Notion | Leaving Notaku costs nothing; leaving Notion see above | Publishing a Notion workspace as a site |

---

## 🏷️ Labels used in these files

- **[Fact]** — stated in official documentation or tested; the source is linked.
- **[Opinion]** — the author's judgement; others may reasonably disagree.
- **[Tested]** — checked by the author on the date given; may change.
- **[Unverified]** — claimed by the vendor or recalled from use; not checked here.

---

## 🤝 Adding a system

Short template: *what it is → what a user does with it → what it is good for → what hurts → how to leave → sources.* Keep it under about two screens and add one comparison row to the table above.

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
