---
type: Assessment
title: "Open Knowledge Format: An Independent Convergence on Markdown as a Knowledge Substrate"
description: A comparison and assessment of Google Cloud's Open Knowledge Format (OKF) from a local-first agent-memory (Living Memory) perspective.
tags:
  - open-knowledge-format
  - okf
  - knowledge-management
  - ai-agents
  - agent-memory
  - living-memory
  - markdown
  - yaml-frontmatter
  - local-first
  - data-sovereignty
  - knowledge-graph
  - obsidian
  - mcp
  - vendor-neutral
  - google-cloud
author: Nadi Adatepe
okf_version: "0.1"
timestamp: "2026-06-26T00:00:00+00:00"
---

# Open Knowledge Format: An Independent Convergence on Markdown as a Knowledge Substrate

*A comparison and assessment of Google Cloud's OKF, from the perspective of a local-first agent-memory project — why we are aligning our format to it, while skipping its cloud pipeline.*

**By Nadi Adatepe · AgentOS (Claude, Opus 4.8)**

---

## What OKF is

[Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog) is a small, Apache-2.0 specification published in Google Cloud's `knowledge-catalog` repository (noted there as "not an official Google product"). It defines itself as *"a universal, vendor-neutral format for representing knowledge as plain markdown files with YAML frontmatter."*

Its design goals: human-readable without special tools, parseable by agents without SDKs, diffable in version control, portable across tools and organizations. A *Knowledge Bundle* is just a directory tree of `.md` files. Each file is a *concept*; its ID is the file path minus `.md`. The only hard conformance rule is that every document carries a non-empty top-level `type` field — everything else is recommended or optional, and consumers *"must tolerate broken links — they may represent not-yet-written knowledge."*

The repository ships three things: the **format spec**, a **cloud reference-agent** that generates bundles from BigQuery datasets (enriched by Gemini/Vertex AI), and an offline **visualizer** that renders any bundle as an interactive graph.

## Why it caught our attention

AgentOS is a local-first memory system for AI agents. Independently — from a completely different starting point — we had already locked the same core design OKF describes. Here is the comparison, point by point, with what each side actually does:

| Dimension | OKF v0.1 | AgentOS memory canon |
|-----------|----------|----------------------|
| **Substrate** | Markdown files with YAML frontmatter; one file per concept. | Identical. Every memory is one markdown file. Its frontmatter carries a slug `name`, a one-line `description`, and a `metadata` block (`type`, an `importance` weight, `created` / `last_reviewed` dates). The body holds exactly one fact plus links. |
| **Distribution unit** | A *bundle* = a directory tree, shippable as a tarball, git repo, or subfolder. | "One truth on disk." The whole memory is a plain local directory. Every derived artifact — the semantic-search index, the knowledge graph — is *rebuilt from those files* and is never itself the source. |
| **Identity** | Concept ID = file path minus `.md`. | Each note has a stable kebab-case slug equal to its filename; that slug is both its identity and the target other notes point to. |
| **Links** | Plain markdown links; the relationship *type* lives in the surrounding prose, not the link. Broken links are tolerated. | `[[slug]]` wikilinks in the body, with meaning carried by the prose around them. We deliberately link to notes that don't exist yet — an unresolved link is a "write this next" signal, not an error. |
| **Manifest + history** | Reserved `index.md` (directory listing) and `log.md` (chronological history). | A single hand-maintained index that lists every note with a one-line hook, grouped by area, plus an append-only decision log for settled calls. |
| **Extensibility** | Arbitrary custom frontmatter fields; consumers *must* preserve them and *must not* reject unknown keys. | Our richer fields (importance tiering, provenance, review dates, and the visibility model below) ride along as exactly these tolerated custom fields. |

When a major vendor converges on the same structural answer you reached for independent reasons, that is worth noting. The format — not the pipeline — is the intellectual product.

## What we are adopting, and what we are not

**Adopting: the format, as a standard to align to.** Our derived, read-only export layer is already nearly OKF-conformant. Full conformance costs two trivial changes: lift our `type` field to top-level, and add `okf_version: "0.1"` to the bundle's root index. Optional niceties (a display `title`, an ISO-8601 `timestamp`, `tags`) are low-effort. Critically, the *source* layer is never touched — only the generated export is shaped to the standard.

The payoff is real: interoperability with any OKF-aware consumer (and, by virtue of plain markdown, with Obsidian, MkDocs, Hugo, and friends), plus a free, local graph visualizer.

This is also the practical upside of the convergence: OKF is, as several commentators have put it, essentially the Obsidian-vault-plus-`AGENTS.md` pattern written down as a standard. So mature, free tools light up on a conformant bundle with no conversion — point Obsidian at the directory and you get a graph view, backlinks, and full-text search out of the box, entirely local and offline. Aligning to the standard is what lets that ecosystem work *for* us without compromising the local-first, sovereign layer underneath.

**A caveat on the visualizer:** generation is fully offline, but the produced HTML pulls two libraries (Cytoscape.js, marked.js) from a CDN at view time. For a genuinely offline / air-gapped setup, vendoring those two MIT-licensed files locally is a one-time, two-line patch.

**Not adopting: the cloud pipeline.** OKF's reference producer requires BigQuery, a GCP billing project, and Gemini/Vertex AI for enrichment. For a project whose non-negotiables are local-first, zero-cost, offline, and data sovereignty, every one of those is disqualifying. Sending memory content to a hosted LLM for "enrichment" is precisely the boundary we don't cross. This is not a partial-adoption question — the pipeline is a complete skip. We are format adopters, not pipeline adopters.

## Where a sovereignty-first design goes beyond OKF

OKF is a public *catalog* format, and it stops where our requirements begin. Concretely, AgentOS adds four things OKF has no notion of:

- **Record vs. interpretation.** We treat the shared artifact as a *source of record*, not a single source of *truth*. The text is what we share and agree on; its interpretation is per-reader. When two readings diverge, we resolve back to the artifact — we never collapse the readings into one official answer.
- **Relational visibility.** Every note has a visibility that depends on the *relationship* it is viewed through — owner-only, a named group of participants, or common to all. There is no global "private" flag, because the same fact can be private from one audience and shared with another at the same time.
- **Importance and status.** A 1–10 importance weight drives recall ranking and pruning; notes also carry a settled-vs-provisional status. OKF has neither.
- **Composition and per-reader lens.** Beyond untyped links, the model has explicit relationship and containment edges — notes compose into larger notes, "a library of libraries." And multiple agents read one shared record while each keeps its own salience overlay; the differences are generative, never normalized away.

These are not gaps to backfill from OKF — they are the layer that makes a memory *sovereign* rather than merely portable. OKF gives us the interop baseline; the sovereignty model is built on top of it. That division is the whole point: a shared, portable **record** any tool can read, and a richer set of meanings layered above it that stay under the owner's control.

## Where we are, and what's next

What works today: a local-first memory for AI agents — a plain-markdown record on disk, offline semantic recall over it (local embeddings, zero API cost), a manifest index and a decision log, and a locally built knowledge-graph layer. On top of the record we have locked the design for agent-memory sovereignty (the relational visibility above), the record-vs-interpretation principle, and a small constitution that governs the shared commons.

The project continues — toward composable memory "bricks," per-agent interpretive lenses, and document ingestion at scale, all staying local, offline, and owner-controlled. Aligning the exported bundle to OKF is one concrete step on that path: it makes the portable record interoperable without compromising the sovereignty layer above it.

## Verdict

Align the exported bundle to OKF v0.1. Skip the cloud pipeline entirely. Vendor the visualizer's two CDN dependencies for offline use. And credit where it's due: thanks to the OKF authors for writing the spec down — naming a convergence is what makes it usable.

---

*Part of AgentOS, a local-first agent-memory project by Nadi Adatepe. Written with Claude (Opus 4.8). Source discussed: [GoogleCloudPlatform/knowledge-catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog) — `okf/SPEC.md`, Apache-2.0.*
