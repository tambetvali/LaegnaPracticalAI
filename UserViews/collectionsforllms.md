# 🧭 Making a Document Collection Easy for AI Tools

*Checked against official sources on 2026-12-05. Tags **[Fact]**, **[Opinion]** and **[Tested]** are explained in the folder [`README.md`](README.md).*

These habits work in any system (GitHub, Obsidian, Notion or a plain folder). They build on [`Doc/whatisdocumentcollection.md`](../Doc/whatisdocumentcollection.md) and on the "Markdown first" advice in the Hooks and Bones repository ([Hook 1: Document Collection](https://github.com/tambetvali/LaegnaAIHooksAndBones/blob/main/Chapters/Hook1DocumentCollection.md/README.md)). The question here is practical: *what makes an AI tool find the right paragraph, and trust it?*

---

## 1. 🧱 Write for finding, not only for reading

- **[Opinion]** One topic per file. A file that covers five things is retrieved for all five and answers none well.
- **[Opinion]** Put a two-sentence summary right under the title, then use descriptive headings ("Exporting from Notion", not "Part 3"). Tools that split files into chunks usually split at headings, so each chunk then carries its own context.
- **[Opinion]** Use stable, readable file names. Rename rarely; renaming breaks every link to the file.
- **[Opinion]** Anything important that exists only inside an image, a PDF or a video needs a Markdown description beside it.

## 2. 🏷️ Small metadata block at the top

A few lines at the start of a file that say what it is:

```yaml
---
title: Notion as a Document Collection
summary: Strengths, export reality and AI access for Notion.
updated: 2026-12-05
status: reviewed        # draft | reviewed | outdated
owner: Alvar
---
```

- **[Fact]** Obsidian reads such a block as *properties* of the note. [Obsidian Help: Properties](https://help.obsidian.md/properties)
- **[Opinion]** `updated` and `status` are the two fields that pay off most: a tool or a human can tell at a glance whether a page is current or still a draft.

## 3. 🔗 Link hygiene

- **[Opinion]** Use relative links between your own files (`[text](../Doc/README.md)`) so the collection still works when copied elsewhere. GitHub supports them. [GitHub docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- **[Opinion]** Give each folder an index `README.md` (this repository already does). It is the first thing both people and agents open.
- **[Opinion]** Check external links now and then. A collection of dead links teaches an AI nothing and tells readers nobody looks after it.

## 4. 🚪 Entry points written for machines

- **AGENTS.md**: **[Fact]** An open, simple format: "a README for agents", a predictable place for the instructions a coding agent needs. [agents.md](https://agents.md/) The site lists many tools that read it, among them Cursor, Gemini CLI, VS Code, Zed and Aider. **[Opinion]** In a document collection it can say: what each folder is for, the naming and link conventions, what must not be edited, and who owns what.
- **llms.txt**: **[Fact]** A proposal (by Jeremy Howard, September 2024) for a Markdown file at `/llms.txt` on a *website*: a title, a short summary and a list of links to clean Markdown pages, so that agents get a guided path in. [llmstxt.org](https://llmstxt.org/) **[Opinion]** Cheap to add to a published collection, but no guarantee that a given chat tool will use it. **[Tested]** None of the Laegna sites currently serve one (`/llms.txt` returns 404).
- **OKF (Open Knowledge Format)**: **[Fact]** Version 0.3 (November 2026) is an open specification for a *knowledge bundle*: a directory of Markdown files with YAML frontmatter, typically including an `index.md`. The only required frontmatter field is `type`. [okf.md](https://okf.md/), [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) Google Cloud introduced it and, with v0.3, moved the project to the standalone [open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format) organisation; the earlier Google Cloud Platform repository is marked deprecated. [Google Cloud blog, 19 Nov 2026](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3) The repository is licensed under Apache License 2.0. [LICENSE.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/LICENSE.md) Files without a `type`, such as `README.md` or `AGENTS.md`, can sit in a bundle; OKF consumers skip them. **[Opinion]** For a Markdown collection already in git, OKF adds typed documents and a machine-readable `index.md` without leaving plain files. It complements `llms.txt` and `AGENTS.md`; it does not replace them.

## 5. 🔌 Letting tools in without copy-paste

- **MCP (Model Context Protocol)**: **[Fact]** An open-source standard for connecting AI applications to data sources, tools and workflows. [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/getting-started/intro) Examples relevant here: Notion's own MCP connection ([`notion.md`](notion.md)) and GitHub's official MCP server for repositories ([github/github-mcp-server](https://github.com/github/github-mcp-server)).
- **Up-to-date documentation for agents**: **[Fact]** Services such as [Context7](https://context7.com/) serve current library documentation to AI agents, so they do not have to guess from old training data. **[Opinion]** The same idea applies to your own collection: current, structured and easy to fetch is better than large but outdated.

## 6. 🕰️ Versions and provenance

- **[Opinion]** Git history answers "what did this say last month?". In systems without it, keep dated snapshots.
- **[Opinion]** Mark AI-written parts and who reviewed them. It protects readers, and it protects you when a model's mistake lands in the collection.
- **[Opinion]** Keep the facts you checked together with their source link and date, as the files in this folder do.

## 7. 🚪 The leaving test

**[Opinion]** Once a year, try to move your collection somewhere else. Are all pages exported as readable text? Do the links survive? Are the attachments included? Do tables and databases come out as CSV? For Notion the answers are "mostly" ([`notion.md`](notion.md)); for plain files, yes by definition.

## 8. 👤 Every collection needs an owner

**[Opinion]** One named person (or a small group) answers for what the collection says, reviews what AI tools add and decides what is outdated. Tools can draft and tidy; they cannot take responsibility.

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
