---
title: "Cell Ontology release: 360 new cell types, and a curation agent in production"
slug: "cl-release-2026-11"
description: "The 13 November 2026 Cell Ontology release adds 360 classes — and for the first time a substantial share of the merged editorial work was authored by an evidence-grounded curation agent."
summary: "360 new classes, 276 of them mouse brain cell types stable across two independently generated whole-brain taxonomies, each linked to reference data, scored marker sets and spatially derived locations — and 27 of 77 merged pull requests authored by CLARA."
date: 2026-11-13
lastmod: 2026-12-03
draft: false
weight: 50
categories: ["Releases"]
tags: ["Cell Ontology", "agentic AI", "CLARA", "brain"]
contributors: []
pinned: true
homepage: false
seo:
  title: ""
  description: "Cell Ontology release 2026-11-13: 360 new cell types, 276 new mouse brain types linked to ABC Atlas reference data, and agentic curation running in production."
  canonical: ""
  noindex: false
---

The [13 November 2026 Cell Ontology release](https://github.com/obophenotype/cell-ontology/releases/tag/v2026-11-13) is out: **360 new classes, 362 new text definitions and 729 new synonyms**.

## 276 new mouse brain cell types

These cover taxonomy nodes — cell sets — that are *stable* between the Whole Mouse Brain taxonomy v1 ([Yao et al. 2023](https://doi.org/10.1038/s41586-023-06812-z)) and the new consensus Whole Mouse Brain taxonomy, which merges WMBv1 single-cell data with the Macosko lab's whole-brain single-nucleus data ([Langlieb et al. 2023](https://doi.org/10.1038/s41586-023-06818-7)). Stability across independently generated datasets is the point: these are the cell sets you can rely on as reference targets.

### Every one of them is traceable back to the data

This is what we think makes these terms worth using, so it's worth being explicit about what each one carries.

**A direct link to the reference data.** Every new mouse brain type has a `seeAlso` link into the [Allen Brain Cell (ABC) Atlas](https://knowledge.brain-map.org/abcatlas) that opens the atlas on the exact cell set the term was created from — not the atlas front page, but the cluster itself, in context. Each also links the corresponding `h5ad` data file, served from `purl.brain-bican.org`. You can go from a term to the cells behind it in one click.

**Marker sets with scores, not assertions.** Markers are recorded as first-class marker set entities rather than a string of gene symbols. Each set carries:

- an **F-beta score** ([STATO:0000663](https://www.ebi.ac.uk/ols4/ontologies/stato/classes?obo_id=STATO:0000663)) and a **precision** value ([STATO:0000416](https://www.ebi.ac.uk/ols4/ontologies/stato/classes?obo_id=STATO:0000416)), quantifying how well that combination actually discriminates the cell set in the reference data;
- each gene resolved to an **NCBI Gene** identifier, not a bare symbol;
- a link to the **markers on the ABC Atlas**, so you can see the expression for yourself;
- a citation to the paper the marker set was derived from.

So a marker claim in the ontology comes with a number attached and a way to check it. A set scoring 0.82 and one scoring 0.98 are not presented as equivalent.

**Location derived from spatial transcriptomics.** Anatomical location is not inherited from a dissection label. It is derived from **MERFISH** spatial transcriptomics data ([EFO:0008992](https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO:0008992)), recorded with the proportion of cells falling in each region, and expressed using terms from the **[Allen Mouse Brain Atlas ontology (MBA)](https://www.ebi.ac.uk/ols4/ontologies/mba)** — one of the [brain atlas ontologies](/team/projects/brain-atlas-ontologies/) we build and map to Uberon. MBA terms in turn cross-reference the corresponding region page on the [Allen Brain Atlas](http://atlas.brain-map.org/) site.

That gives an unbroken chain: cell type → region → the atlas viewer showing that region.

> **A worked example.** [pinealocyte (Mmus)](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:4306426) (`CL:4306426`) is defined by selective expression of *Cngb3* and *Ush2a*; that marker set scores an F-beta of 0.82 with precision 0.93, cites [Yao et al. 2023](https://doi.org/10.1038/s41586-023-06812-z), and links to both genes on NCBI Gene and to the markers on the ABC Atlas. Its location is given as [MBA:997 (brain)](https://www.ebi.ac.uk/ols4/ontologies/mba/classes?obo_id=MBA:997) and [MBA:129 (third ventricle)](https://www.ebi.ac.uk/ols4/ontologies/mba/classes?obo_id=MBA:129), from MERFISH data, each of which links out to the Allen atlas viewer.

### Meeting the data-driven types halfway

Data-driven types are only useful if they connect to what neuroscientists already know, so we have extended the ontology's classical and grouping types to meet them: **48 new region × neurotransmitter grouping classes**, e.g. [hypothalamus histaminergic neuron](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020136) and [medial ganglionic eminence derived GABAergic neuron](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020124) — alongside classical types such as [hippocampal bistratified interneuron](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020075) and [hippocampal trilaminar cell](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020077).

The release also untangles a long-standing conflation. "Interneuron" is now [interneuron (sensu lato)](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0000099), split into [local interneuron](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0004001) and [projection neuron](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020139), with the old short-range and long-range CNS interneuron classes obsoleted.

## A proper gut epithelium, and more

As part of our work on the [Human Cell Atlas](https://www.humancellatlas.org/) integration atlases — available through the [Cell Annotation Platform (CAP)](https://celltype.info) — we are working towards complete coverage of HCA atlas cell types in CL, with links to reference data on CAP. Relevant edits this month:

Fifteen new terms plus a wave of renames finally give the crypt–villus maturation axis a real representation: progenitor → immature → intermediate → mid-villus → villus tip, with the matching crypt series for colon. This supports the Human Cell Atlas gut atlas. Kidney gained new terms too — including [Norn cells](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020120), the EPO-producing interstitial stromal cells that sense hypoxia.

In work with the [HuBMAP](https://hubmapconsortium.org/) Human Reference Atlas and Pan Azumith projects we added terms for bone marrow endothelia, adipose mesothelium, tonsil, pancreatic islet and salivary gland.

On the comparative side, the ontology is reaching beyond mammals: [crustin hemocyte](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020078) and [TGase hemocyte](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020079) from penaeid shrimp, [hepatopancreas resorptive](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020081) and [fibrillar cells](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:0020082).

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

**Explore:** [full release notes](https://github.com/obophenotype/cell-ontology/releases/tag/v2026-11-13) · [Cell Ontology on OLS](https://www.ebi.ac.uk/ols4/ontologies/cl) · [CL on GitHub](https://github.com/obophenotype/cell-ontology) · [ABC Atlas](https://knowledge.brain-map.org/abcatlas)
