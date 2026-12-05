# 🐙 GitHub + Markdown (and VSCode) as a Document Collection

*Checked against official documentation on 2026-12-05. Tags **[Fact]** and **[Opinion]** are explained in the folder [`README.md`](README.md).*

The plainest option: a folder tree of `.md` files, stored in a git repository, shown by GitHub and edited in any editor you like. This repository is itself an example. The general description is in [`Doc/documentcollectionformat.md`](../Doc/documentcollectionformat.md); this page adds what a group needs when several people write together.

---

## 🧰 What you get

- **[Fact]** GitHub shows Markdown files as formatted pages, and supports **relative links and image paths** between files in the same repository. [GitHub: basic writing and formatting](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- **[Fact]** Diagrams written as text (Mermaid and others) render in Markdown files, issues, discussions and pull requests. [GitHub: creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- **[Fact]** Pressing `.` while browsing a repository opens the browser-based **github.dev** editor, so a contributor needs no local setup. [GitHub: github.dev editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor)
- **[Fact]** A file can be edited in the browser and the change proposed to the owner as a pull request. [GitHub: editing files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
- **[Fact]** VSCode has Markdown editing and a side-by-side preview built in. [VS Code: Markdown](https://code.visualstudio.com/docs/languages/markdown)
- **[Fact]** GitHub Pages can publish a repository as a static website. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- Version history is built in: every change has an author, a date and a reason.

## 🤝 Working together on prose

A workable routine for a small group:

1. One topic per file; each folder has a `README.md` as its index (this repo already does that).
2. Anyone can propose a change as a small pull request about one thing.
3. The owner of the area reviews, edits and merges. Discussion happens in the pull request, not in the file.
4. If text was written with AI, say so near the top, as the main [`README.md`](../README.md) does, and say who checked it.

**[Opinion]** A named owner per folder matters more than the tool. Without one, collections drift: contradictory pages, stale numbers, nobody who feels responsible for the whole.

## 🆚 Compared with the other systems

- **Obsidian** reads the same files, so a repo can be opened as a vault. **[Opinion]** Use standard `[text](relative/path.md)` links if both GitHub and Obsidian readers matter; `[[wikilinks]]` are an Obsidian convention that other renderers may not follow.
- **Notion** is easier for people who dislike files, but it is harder to leave ([`notion.md`](notion.md)).

## ⚠️ Things that hurt

- **[Opinion]** Git is a barrier for some contributors. The browser editor lowers it; it does not remove it.
- **[Opinion]** Large images and videos bloat a repository. Keep heavy media elsewhere and link it, with a short Markdown description beside each link.
- **[Opinion]** When two people edit the same paragraph, the result is a merge conflict. Small files and small pull requests avoid most of them.

## 📝 Author's note

Most of what I build keeps its documentation in Markdown next to the code, plus an `AGENTS.md` that tells AI agents the conventions (see [`collectionsforllms.md`](collectionsforllms.md)). I choose it for the history and for being able to leave any tool without asking permission.

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
