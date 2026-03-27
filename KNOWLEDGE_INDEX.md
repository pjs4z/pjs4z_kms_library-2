# The Reset Order — Knowledge library index

This repository holds company narrative, product architecture, brand voice, and retrieval-oriented exports. Use this page as the **single map**: it collapses the numbered folders into a small topic model, points to **canonical** markdown where one exists, and records **deduplication** so you do not maintain the same bytes twice.

---

## 1. How the library is organized (simplified)

| Layer | Role | Where to look |
| --- | --- | --- |
| **A — Company narrative** | Positioning, product story, mentors, recovery framing | `1_what_were_about/` (start with `company-information.md`) |
| **B — Problem & evidence** | Addiction thesis, research notes | `2_problem_definition_and_solution_hypothesis/` |
| **C — Brand & voice** | Coach Bear, tone, storytelling | `3_brand_dna/` (see `coach-bear/`) |
| **D — Methodology** | Programs, metrics, techniques | `4_methodology/` (mostly **JSON chunks** for RAG; pair with processed docs or `9_…`) |
| **E — Mythology** | Canon / narrative assets | `5_mythology_cannon/` (chunk stores; no top-level `.md` today) |
| **F — System architecture** | Pipelines, prompts, platform docs | `6_system_architecture/*.md` |
| **G — Theory** | Academic / cross-cutting references (not product-specific) | `7_theory_references/` |
| **H — System components** | Dopamine model, supplements, simulation specs | `8_system-components/` — **canonical dopamine bundle**: `8_system-components/dopamine-model 21e5b735d5538196aa6cc40c2fd6b7aa/` |
| **I — Processed slices** | Searchable, YAML-front-matter exports by concern | `9_processed_company_docs/` (prefixes below) |

**Rule of thumb:** Prefer **`1_what_were_about`** for human-readable “what we believe.” Prefer **`9_processed_company_docs`** when you need a **named slice** (vision-, architecture-, persona-, etc.). Use **numbered folders 4–6** when you need **chunk JSON** for embeddings or traceability to source doc IDs.

---

## 2. Canonical entry points (by topic)

| Topic | Start here |
| --- | --- |
| Company & product overview | `1_what_were_about/company-information.md` |
| Founder voice & brand pillars | `1_what_were_about/founder/` (multiple focused guides) |
| Recovery framing (standalone) | `1_what_were_about/recovery-framework.md`, `1_what_were_about/our-views-on-aa.md` |
| Problem / solution thesis (source) | `2_problem_definition_and_solution_hypothesis/rethinking-addiction.md`, `Problem Definition and Solution Hypothesis 21e5b735d553819d9c8ff97e2f866ea9.md` |
| System architecture (source) | `6_system_architecture/SYSTEM_ARCHITECTURE.md`, `SYSTEM_ARCHITECTURE_PHILOSOPHY.md`, `CONTENT_GENERATION_PIPELINES.md` |
| Dopamine model stack | `8_system-components/dopamine-model 21e5b735d5538196aa6cc40c2fd6b7aa/` (definitions, simulation, supplements subtree) |
| Processed “one topic per file” | `9_processed_company_docs/` — see §3 |

---

## 3. `9_processed_company_docs` — prefix guide

Files are named `{prefix}-{slug}.md`. Counts (for navigation only):

| Prefix | Typical content |
| --- | --- |
| `architecture-` | Schemas, platform, pipelines, dopamine technical specs |
| `vision-` | Mission, doctrine, product vision, storytelling bible |
| `process-` | Onboarding, methodology, pipelines, operational guides |
| `design-` | Design system, typography, color, art direction |
| `persona-` | Character bibles and role-specific GPT guides |
| `reference-` | External research, supplements, narrative references |
| `strategy-` | Positioning, MVP, strategic frameworks |
| `concept-` | Cross-cutting conceptual essays |

**Semantic overlaps (not byte-duplicates):** several pairs cover similar titles (e.g. `architecture-system-architecture.md` vs `architecture-systemarchitecture.md`, `vision-rethinking-addiction.md` vs `vision-rethinking-addiction-2.md`). Treat them as **versions or extracts** until you explicitly merge them.

---

## 4. Deduplication log (exact duplicate files removed)

The following pairs were **byte-identical**; the second path in each pair was removed to avoid maintaining two copies.

| Kept | Removed (duplicate) |
| --- | --- |
| `6_system_architecture/SYSTEM_ARCHITECTURE_PHILOSOPHY.md` | `6_system_architecture/A Reference-Driven Philosophy for Building Creativ 23b5b735d5538027a087cf9a19ae027d.md` |
| `7_theory_references/knowledge-theory/first-principles-prompt-engineering.md` | `7_theory_references/knowledge-theory/canonical-knowledge-prompt-engineering.md` |
| `7_theory_references/knowledge-theory/krr.md` | `7_theory_references/knowledge-theory/knowledge_representation_and_reasoning.md` |
| `7_theory_references/knowledge-theory/minsky-frames.md` | `7_theory_references/knowledge-theory/minsky_frames.md` |
| `8_system-components/dopamine-model 21e5b735d5538196aa6cc40c2fd6b7aa/…` (same basename) | Same-named file at `8_system-components/` root (8 dopamine-related markdown files) |
| `8_system-components/Storytelling Pipeline (Feature Description) 2395b735d553807c8860caa7c9548f7d.md` | `…/Storytelling Pipeline (Feature Description) 2395b735d553807c8860caa7c9548f7d copy.md` |

**Canonical dopamine path:** after cleanup, authoritative copies of the duplicated dopamine docs live only under:

`8_system-components/dopamine-model 21e5b735d5538196aa6cc40c2fd6b7aa/`

---

## 5. Related assets (not deduplicated here)

- **JSON chunk folders** under `1_`–`6_`, `8_`: embedding/RAG shards; they reference `doc_id`s and are not redundant with whole markdown files.
- **Supplement molecule pages** under `8_system-components/.../Supplements .../`: many small `.md` files; they are structured data, not duplicates of the main model docs.

---

*Last updated: 2025-03-27 — index and duplicate cleanup applied in the same change set.*
