---
title: "Agentic Skills"
slug: "skills"
description: "Installable agentic skills for atlas curation — atlas-skills and cap_skills — and the schema, hooks and evals each one is held to."
summary: ""
date: 2026-12-07
lastmod: 2026-12-07
draft: false
weight: 845
toc: true
seo:
  title: ""
  description: "atlas-skills and cap_skills: installable Claude Code plugins from the Cellular Semantics team for working with single-cell atlases, the literature behind them, and the Cell Annotation Platform."
  canonical: ""
  noindex: false
---

Most of the agentic work we do turns out to reuse the same handful of capabilities: read the `obs` table of a remote atlas without downloading it, work out which columns hold the authors' own annotations, get hold of a paper as structured text, map a free-text tissue name to an ontology term, pull marker genes from CAP. Each of those was first written inside a single project, and each was then wanted by the next one.

So we factor them out. A capability that has proved itself in one project becomes a **skill**: a self-contained, installable unit that any agent — ours or yours — can pick up and use. Two repositories hold them, and both are public.

## What a skill is here

A skill is a plugin for [Claude Code](https://claude.com/claude-code), installable on its own, that teaches an agent how and when to use a capability.

The division we hold to is that **skills hold judgment** and **packages hold deterministic logic**. The skill text says when a capability applies, how to read what comes back, and what the traps are. Anything you would want a unit test for lives in a normal Python package with a `pyproject.toml`, tests and tagged releases. A skill calls that code through a command-line interface; it never contains non-trivial code of its own.

This matters more than it sounds. Code written inside a skill directory has no dependency specification and no tests, so it rots quietly. An installed plugin only receives its own directory, so a skill that reaches sideways into its repository breaks the moment someone installs it. And packaged code is reusable by other agents, by notebooks and by people, rather than only by the skill it was written for.

Skills also have to be *tolerant on input and strict on output*. A skill may recognise a schema; it must not require one unless the operation is genuinely impossible without it. Loose input is only affordable because the output shape is fixed — that is what makes a chain of skills checkable.

## atlas-skills

Skills for working with published single-cell atlases and the literature behind them. Portal-agnostic: they work against any atlas you can reach by URL. Each skill installs on its own.

| Skill | What it does |
|---|---|
| `remote-h5ad-obs` | Reads the per-cell `obs` table out of a remote h5ad over HTTP range requests, without downloading the expression matrix. |
| `author-annotation-columns` | Works out which `obs` columns hold the authors' own cell-type, tissue, stage and disease annotations, as against the portal's standardised fields, cluster indices and QC. |
| `paper-access` | Retrieves papers as tagged article XML where it can be had, probes how much of each a search index actually holds, fetches supplementary material, and says honestly which papers nobody can reach. |
| `map-to-ontology` | Maps annotator-written tissue, cell-type and stage strings to ontology terms from lexical and graph evidence, with per-ontology advice for the conventions that produce confidently wrong answers. |
| `gene-identity` | Resolves a gene or protein name in a paper to an NCBI Gene record, or says why it names no single gene, with every identifier taken from a lookup rather than from memory. |
| `convert-cell-positions` | Converts per-cell spatial transcriptomics tables (MERFISH and similar) into one AnnData layout with native and CCF coordinates and taxonomy accessions, settling coordinate space, axis order and units from measured evidence. |

**Status:** Public, installable, in active development. [GitHub](https://github.com/Cellular-Semantics/atlas-skills)

```sh
claude plugin marketplace add Cellular-Semantics/atlas-skills --scope local
claude plugin install paper-access@atlas-skills --scope local
```

## cap_skills

Skills for the [Cell Annotation Platform](https://celltype.info) (CAP), built on its public GraphQL API. No browser, no authentication, no h5ad download — everything is computed server-side and fetched as JSON.

| Skill | What it does |
|---|---|
| `cap-datasets` | Searches the CAP dataset catalogue by name, project, cell type or labelset, and filters to a consortium such as the Human Cell Atlas. |
| `cap-degs` | Pulls CAP-computed differential expression per cell type, or between arbitrary sets of cells — a cell type within one tissue against a region-matched background, say. |
| `cap-gene-expression` | Summarises per-cell expression of named genes per cell type: fraction of cells expressing and mean expression, optionally cross-tabulated against tissue, disease or donor. Answers whether a marker is actually expressed, rather than whether it ranks highly in a DE list. |
| `cap-feedback` | Reads the community feedback left on a dataset's cell-type labels, including `refine` entries proposing a replacement ontology term and `split`/`merge` proposals with marker evidence. Finds corrections that were filed but never applied. |

**Status:** Public, installable, in active development. [GitHub](https://github.com/Cellular-Semantics/cap_skills)

## How these relate to the rest of our work

The skills repositories are where capability goes once more than one project needs it.

- [**ask-census**](/team/projects/agentic-workflows/) and the atlas query work are where remote `obs` reading and author-column identification were first needed, and where they are still used.
- [**Atlas-reporter**](/team/projects/agentic-workflows/) drove `paper-access` and `gene-identity`: generating literature-grounded reports on cryptic atlas cell type names means retrieving papers reliably and never inventing an identifier.
- [**evidencell**](/team/projects/agentic-workflows/) is the origin of the hooks approach described below. Its anti-hallucination hooks block any write to the knowledge base that fails schema validation, cites a PMID not in the reference set, or quotes text that is not in the source. That pattern is general, and is being pulled out of evidencell into skills that any project can install.
- [**CLARA**](/team/projects/agentic-workflows/) and Cell Ontology curation supply the ontology mapping problems that `map-to-ontology` exists to handle.
- [**Cell Annotation Schema**](/team/projects/standards-and-tools/) is the output contract several of these skills are converging on.

Expect this list to grow rather than settle. The pattern is deliberate: solve a problem once inside a project, and factor it out when the second project asks for it.

## The development ladder

An agentic skill that produces plausible output is not the same as one you can rely on. We track each skill against four levels, and a skill sits at the highest level it has reached *contiguously* — hooks written before any eval exists do not make a skill L3.

- **L0 — Unaudited.** The skill exists; nothing about its output is verified.
- **L1 — Specified.** Every output surface is either declared with a JSON Schema or explicitly marked passthrough with its shape documented.
- **L2 — Evaluated.** At least one eval case with a fixed prompt and an expected behaviour, runnable against the published plugin.
- **L3 — Guarded.** Hooks validate schema and identifiers on the skill's outputs while the agent is working, and the catch rate has been measured against known-bad inputs.

### Why in that order

Schemas come first because an eval with no declared output shape has very little to assert against, and a hook with no schema has nothing to parse. Where a shape genuinely belongs to the input data — an `obs` table dump, where the columns are whatever that atlas has — a column-level schema would be fiction. But passthrough still owes a floor: row identity survives and is named `cell_id`, row count and order are unchanged or the change is stated, and the declared format is the format the file actually is. The cell ID is worth naming because it is the easiest part of a dataframe to drop by accident and the hardest to notice missing. The file looks perfectly well-formed; the loss only surfaces when someone tries to join.

The rule that does the most work: **anything another skill consumes must be declared.** Skill-to-skill interfaces are where undeclared coupling does its damage, because the breakage surfaces in the consumer, long after the change that caused it.

### What hooks catch, and what they do not

Hooks run while the agent is working, not when we remember to run them. In rough order of how much they catch:

1. **Identifier–label agreement** — not merely that a CURIE resolves, but that the label written beside it is the ontology's label or a known synonym. Existence alone catches very little, because nearly every mistyped CURIE resolves to *something*.
2. **Schema compliance** — cheap, structural, and the precondition for the first, since you cannot check identifiers you cannot locate.
3. **Namespace constraints** — this field takes CL only, that one UBERON only, genes must be HGNC or Ensembl for the stated species. Catches cross-species symbol leakage, which is quiet and common.
4. **Provenance** — every identifier or number traces to something a tool actually wrote.

A hook is not finished until its catch rate is known, which means building a corpus by mutating known-good outputs — swap a digit in a CURIE, replace a label with a sibling term's, take a gene from the wrong species, drop a required field — and measuring recall per error class against false positives on the unmutated originals. Several skills now have measured catch rates on this basis.

What hooks cannot check is whether a biological claim is true. That is an eval's job, and no amount of hook coverage substitutes for one. "Has hooks" must never be read as "is correct".

## Related

- [Agentic AI Workflows](/team/projects/agentic-workflows/) — the projects these skills are factored out of
- [Standards & Tools](/team/projects/standards-and-tools/) — the Cell Annotation Schema and supporting tools
- [Projects overview](/team/projects/overview/)
