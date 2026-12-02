---
title: "Cell Ontology"
description: "The Cell Ontology (CL) — the community standard vocabulary of cell types, and the Cellular Semantics team's flagship product."
summary: ""
date: 2026-07-07
lastmod: 2026-07-07
draft: false
weight: 810
toc: true
seo:
  title: ""
  description: "The Cell Ontology (CL) is a dynamic, structured vocabulary of cell types essential for data integration and analysis across single-cell and spatial biology."
  canonical: ""
  noindex: false
---

The **Cell Ontology (CL)** is our flagship product: a dynamic, structured vocabulary of cell types that has become the community standard for annotating single-cell and spatial data. It provides precise, logically defined, cross-species cell type classes that make cell annotations comparable, searchable, and interpretable — turning cell type labels into a gateway to the wider biological knowledge about each cell type.

CL is used to annotate data across major resources including [CELLxGENE](https://cellxgene.cziscience.com/), the Human Cell Atlas, and the [Ontology Lookup Service](https://www.ebi.ac.uk/ols4/ontologies/cl), and is a founding ontology of the [OBO Foundry](https://obofoundry.org/ontology/cl.html).

**Explore:**
[GitHub](https://github.com/obophenotype/cell-ontology) · [Ontology Lookup Service](https://www.ebi.ac.uk/ols4/ontologies/cl) · [Tan et al. (2026), *The Cell Ontology in the age of single-cell omics*](https://doi.org/10.1038/s41597-026-07173-8)

## Aims

We are extending the Cell Ontology to keep pace with the explosion of single-cell and spatial reference data, and to make it the connective tissue between atlases.

### Incorporating transcriptomic reference data

Adding terms — and links from CL classes to the cell types defined in transcriptomic reference atlases — from:

- **BICAN** — the BRAIN Initiative Cell Atlas Network.
- **HCA v1 atlases** — the Human Cell Atlas first-generation reference atlases.
- **Pan-tissue Azimuth (PAZ)** — cross-tissue reference cell types.
- **HuBMAP Human Reference Atlas (HRA)** — anatomy- and cell-type reference for the healthy human body.

### Linking cell types to reference data

Building explicit links from Cell Ontology terms to the transcriptomically defined cell types in these atlases — so that a CL term connects users directly to the reference data, markers and evidence that define it.

## Agentic curation, in production

Cell Ontology curation is no longer purely manual. [CLARA](/team/projects/agentic-workflows/), our evidence-grounded curation agent, now contributes a substantial share of merged editorial work — 27 of the 77 pull requests merged for the 13 November 2026 release — with every change validated against the references cited on the term and reviewed by a human curator before merging.

This matters because reference atlases are growing faster than manual curation can follow. Scaling the ontology without scaling the number of curators means making each assertion cheap to produce *and* cheap to check.

## Related work

- [Single Cell Knowledge Graph](/team/projects/single-cell-knowledge-graph/) — surfaces markers and evidence, and highlights gaps in CL that new data can fill.
- [Standards & tools](/team/projects/standards-and-tools/) — the Cell Annotation Schema and tools for capturing the evidence behind CL annotations.
