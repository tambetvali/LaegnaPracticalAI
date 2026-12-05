# 🌐 Notaku — a Website on Top of Notion

*Checked against the vendor's own pages on 2026-12-05. Tags: **[Fact]**, **[Opinion]**, **[Tested]**, **[Unverified]**, see the folder [`README.md`](README.md).*

**Notaku** takes pages from a Notion workspace and publishes them as a website. You keep writing in Notion; Notaku is the shop window. The Laegna material is published this way at [laegna.notaku.site](https://laegna.notaku.site/). The one-line mention in [`ChatProvider/readme.md`](../ChatProvider/readme.md) ("Notion AI + Notaku") is expanded here.

*This page is written from public documentation, not from daily use. Tambet runs a Notaku site, so corrections from that experience are welcome.*

---

## 🧩 What it is

- **[Fact]** A service that uses Notion as the content system for a docs site, blog, changelog, roadmap or help desk. [notaku.so](https://www.notaku.so/)
- **[Fact]** Listed features: built-in search, hosting on a CDN, social preview images, multi-language sites (each language is a separate Notion page), visitor feedback, e-mail collection, multiple versions of a site, custom domain, and "Ask AI and Semantic Search" over your Notion content. [notaku.so](https://www.notaku.so/)
- **[Unverified]** The AI and semantic-search feature is listed on the homepage; it has not been tested for this page.

## 💶 Plans, as shown on the homepage (monthly billing, excl. VAT)

| Plan | Notion pages | Notes |
|---|---|---|
| Free | 20 | `notaku.site` subdomain |
| Basic | 50 | 1 seat, custom domain, basic customization |
| Business | 150 | 5 seats, advanced customization, custom JavaScript and CSS |
| Business Plus | 2,000 | Unlimited seats, versions, auto sync, host under a subdirectory |

**[Fact]** Pages with content and database items with content count towards the limit; if you exceed it, only part of your pages are synced. Prices are those shown on the page on the date above and may change. [notaku.so](https://www.notaku.so/)

## 🔍 What an AI tool sees

- **[Tested]** A plain HTTP request to `laegna.notaku.site` returns the page text as HTML, so a link-reading assistant that does not run JavaScript can still read it. The same kind of request to the public `notion.site` page returned only a "JavaScript must be enabled" notice (see [`notion.md`](notion.md)).
- **[Tested]** `/sitemap.xml` exists. `/llms.txt` returns 404 on the Laegna site, on `spireason.neocities.org` and on the public Notion page. See [`collectionsforllms.md`](collectionsforllms.md) for what an `llms.txt` is and whether it is worth adding.
- **[Opinion]** For link-based chat ("here is my site, read it"), a server-rendered site like this is more dependable than a raw Notion link.

## ⚠️ Limits worth knowing

- **[Fact]** Notaku does not store your writing; it mirrors it. Your data stays in Notion, so everything on [`notion.md`](notion.md) about exports still applies.
- **[Fact]** The homepage says the service is run by a single developer. **[Opinion]** Fine for a personal site; for anything you cannot lose, keep a Markdown export as a fallback.
- **[Opinion]** Page limits matter for collections: a few hundred small pages hit the Business ceiling faster than expected.

## ❓ Questions for people who use it

1. Does sync lag behind Notion edits, and by how much?
2. Which Notion blocks render badly? (The vendor says "most blocks" are supported.)
3. Has "Ask AI" been worth enabling for readers?

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
