# 🧩 Adjacent Tools: Images, Automation, Graphs

*Checked against official sources on 2026-12-05. Tags **[Fact]**, **[Opinion]** and **[Unverified]** are explained in the folder [`README.md`](README.md).*

Three tools that are not document-collection systems themselves but sit right next to one. Each is described in the same order: what it is, what it can do for a collection, what to watch out for.

---

## 🎨 ComfyUI: the image side

**What it is.** **[Fact]** A node-based interface and engine for generative models: you wire nodes into a *workflow* to produce images, video, 3D, audio and more. It runs locally on Windows, Linux and macOS (desktop app or portable install), or in the vendor's cloud. [comfy.org](https://www.comfy.org/), [ComfyUI on GitHub](https://github.com/Comfy-Org/ComfyUI) The code is licensed under GPL-3.0.

**For a collection.** [`Images/README.md`](../Images/README.md) describes the "prompt in a chat, picture in a free web generator" routine, with a table of such generators. ComfyUI is the local, repeatable alternative to those generators:

- **[Fact]** By default every PNG written by *Save Image* contains the workflow that made it; dragging the PNG onto the ComfyUI canvas opens the same workflow again. [ComfyUI docs: first image](https://docs.comfy.org/get_started/first_generation) **[Opinion]** That makes a chapter image reproducible: keep the PNG next to the text, and anyone can regenerate or adjust it.
- **[Fact]** A local API exists for running workflows from other programs. [ComfyUI on GitHub](https://github.com/Comfy-Org/ComfyUI)
- **[Opinion]** If an image style has to match across a whole collection, a saved workflow gives that more reliably than retyping prompts.

**Watch out for.** **[Opinion]** It needs more setup than a web generator: you download model files and need a capable graphics card (the project targets local consumer hardware; requirements depend on the model). Each model has its own licence; check it before publishing images under CC BY-NC-SA. **[Fact]** Its "partner nodes" give access to closed models; check their terms and costs. [ComfyUI on GitHub](https://github.com/Comfy-Org/ComfyUI)

*Entry in the format of `Images/README.md`:*

> **ComfyUI** — https://www.comfy.org/ · **Free credits:** none needed locally (hardware and model downloads instead) · **Login:** not for local use · **Input:** node workflow · **Links:** no link ingestion · **Complexity:** High · **Use case:** reproducible, consistent image series

---

## 🔁 n8n: automation around the collection

**What it is.** **[Fact]** A workflow-automation platform with AI agent, tool, memory and vector-store components, and MCP support. [n8n docs: advanced AI](https://docs.n8n.io/advanced-ai/) It can be self-hosted. [n8n docs: hosting](https://docs.n8n.io/hosting/)

**Licence note.** **[Fact]** n8n is **not OSI open source**. It uses the *Sustainable Use License*, which n8n calls "fair-code": you may use and modify it for your own internal business purposes or for non-commercial or personal use, and you may distribute it only free of charge for non-commercial purposes. Files with `.ee.` in the name fall under a separate Enterprise licence. [n8n docs: license](https://docs.n8n.io/sustainable-use-license/) A personal or non-commercial collection like this one fits the licence; a service built on top of it for customers may not.

**For a collection.** **[Opinion]** Collections often fail for lack of upkeep, and routine upkeep can be automated: on a schedule, check for dead links; rebuild an index page or an `llms.txt`; summarise last week's changes; post a reminder to the owner when a page is marked `outdated`. **[Fact]** n8n publishes a self-hosted AI starter kit (Docker Compose with n8n, Ollama, Qdrant and PostgreSQL, Apache-2.0) for trying this on your own machine. [n8n-io/self-hosted-ai-starter-kit](https://github.com/n8n-io/self-hosted-ai-starter-kit)

**Watch out for.** **[Opinion]** Let automations *propose* (open a pull request, send a note) and let a person approve. An unattended AI that rewrites pages breaks the "edited and proofread" promise of the collection.

---

## 🕸️ Neo4j LLM Knowledge Graph Builder: documents to a graph

**What it is.** **[Fact]** An application that turns unstructured sources (PDFs, documents, text files, web pages, YouTube transcripts) into a knowledge graph in Neo4j: chunks with embeddings, plus entities and relationships extracted by an LLM. You can set the extraction schema and then ask questions in chat with GraphRAG, vector search or Text2Cypher. [Neo4j Labs: LLM Graph Builder](https://neo4j.com/labs/genai-ecosystem/llm-graph-builder/), [GitHub](https://github.com/neo4j-labs/llm-graph-builder)

**Status.** **[Fact]** It is a **Neo4j Labs** project: experimental, not part of Neo4j's supported product line. The code is Apache-2.0. [GitHub README](https://github.com/neo4j-labs/llm-graph-builder)

**For a collection.** **[Opinion]** Markdown links already form a graph, and Obsidian's graph view shows it. This tool goes further: it finds relationships *inside* the text, so you can ask "which documents mention the same concept?" or "what connects A and B?". The documentation says it works best on long-form English text and is less suited to tables, CSV files or slide-like images, and that a configured schema improves the result. [Neo4j Labs docs](https://neo4j.com/labs/genai-ecosystem/llm-graph-builder/)

**Running it.** **[Fact]** There is a hosted web app, and a local deployment with Docker Compose; it needs Neo4j 5.23 or newer, and an Aura free-tier database works. [GitHub README](https://github.com/neo4j-labs/llm-graph-builder) The documentation lists several model providers (including Gemini, Claude, Qwen and Diffbot); the README notes that by default only OpenAI and Diffbot are enabled and others need configuration, and that local models via Ollama are available in the development deployment. **[Opinion]** Your documents go to whichever model provider you pick, so for private material prefer a local model, and read the extracted graph before trusting an answer.

*Licensed under CC BY-NC-SA 4.0 like the rest of this repository. Contributed by Alvar Laigna.*
