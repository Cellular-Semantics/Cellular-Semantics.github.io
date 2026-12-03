---
title: "Cell Ontology release: 360 new cell types, and a curation agent in production"
description: "The 13 November 2026 Cell Ontology release adds 360 classes — and for the first time a substantial share of the merged editorial work was authored by an evidence-grounded curation agent."
summary: "360 new classes, 276 of them mouse brain cell types stable across two independently generated whole-brain taxonomies — and 27 of 77 merged pull requests authored by CLARA."
date: 2026-11-13
lastmod: 2026-12-02
draft: false
weight: 50
categories: ["Releases"]
tags: ["Cell Ontology", "agentic AI", "CLARA", "brain"]
contributors: []
pinned: true
homepage: false
seo:
  title: ""
  description: "Cell Ontology release 2026-11-13: 360 new cell types, 276 new mouse brain types, and agentic curation running in production."
  canonical: ""
  noindex: false
---

The [13 November 2026 Cell Ontology release](https://github.com/obophenotype/cell-ontology/releases/tag/v2026-11-13) is out: **360 new classes, 362 new text definitions and 729 new synonyms**.

## 276 new mouse brain cell types

These cover taxonomy nodes — cell sets — that are *stable* between the Whole Mouse Brain taxonomy v1 (Yao et al. 2023) and the new consensus Whole Mouse Brain taxonomy, which merges WMBv1 single-cell data with the Macosko lab's whole-brain single-nucleus data. Stability across independently generated datasets is the point: these are the cell sets you can rely on as reference targets.

Data-driven types are only useful if they connect to what neuroscientists already know, so we have extended the ontology's classical and grouping types to meet them: **48 new region × neurotransmitter grouping classes**, e.g.  hypothalamus histaminergic neuron, medial ganglionic eminence derived GABAergic neuron — alongside classical types such as hippocampal bistratified interneuron and trilaminar cell.

The release also untangles a long-standing conflation. "Interneuron" is now `interneuron (sensu lato)`, split into `local interneuron` and `projection neuron`, with the old short-range and long-range CNS interneuron classes obsoleted.

## A proper gut epithelium, and more

As part of our work on the Human Cell Atlas integration atlases - available through the [Cell Annotaton Platform (CAP)](https://celltype.info), we are working towards complete coverage of HCA atlas cell types in CL - with links to reference data on CAP.  Relevant edits this month.

Fifteen new terms plus a wave of renames finally give the crypt–villus maturation axis a real representation: progenitor → immature → intermediate → mid-villus → villus tip, with the matching crypt series for colon. This supports the Human Cell Atlas gut atlas. Kidney gained new terms too — including Norn cells, the EPO-producing interstitial stromal cells that sense hypoxia.

In work with the HubMap Human Cell Atlas and Pan Azumith projects we added terms for bone marrow endothelia, adipose mesothelium, tonsil, pancreatic islet and salivary gland.

On the comparative side, the ontology is reaching beyond mammals: crustin and transglutaminase hemocytes from penaeid shrimp, hepatopancreas resorptive and fibrillar cells.

## Agentic curation, in production

This is the release where our curation agent shows up at scale. The `ai4c-agent` account authored **27 of the 77 merged pull requests** — and not just cosmetic ones: new term requests, logical definition fixes, and the interneuron refactor described above.

The obvious worry about using AI in curation is that it invents things. That is what [CLARA](/team/projects/agentic-workflows/), our curation pipeline, is built to prevent: it validates assertions on a term against the references cited on that term, rather than against the model's own priors. An assertion a cited source does not support does not get through. Human review and standard ontology QC sit on top of that. The agent changes the throughput, not the standard.

Behind the scenes the tooling moved as well — the new-term-request pipeline migrated from GitHub Copilot to Claude, and CLARA now routes text changes on existing terms for structured review.

## What comes next

Manual curation was never going to keep pace with the growth of reference atlases. We are scaling agentic curation in two directions:

- **Deep-search ingestion** — extracting cell type knowledge from the literature at a rate manual curation cannot match, under the same evidence discipline.
- **Agentic interaction with atlases** — taking marker genes asserted in Human Cell Atlas atlases and checking them against differential expression in the underlying data *and* against the published literature, so that marker assertions in the ontology are evidence-backed rather than inherited. This is the work we are prototyping as [evidencell](/team/projects/agentic-workflows/).

Grounding every assertion in a checkable source is how we scale without losing the thing that makes an ontology worth using.

Our thanks to everyone who contributed to this release, including three first-time contributors.

[Full release notes on GitHub →](https://github.com/obophenotype/cell-ontology/releases/tag/v2026-11-13)
