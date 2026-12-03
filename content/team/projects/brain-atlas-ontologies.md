---
title: "Brain atlas ontologies"
slug: "brain-atlas-ontologies"
description: "Ontologised Allen Brain Atlas anatomies, mapped to Uberon and harmonised across species and developmental stages."
summary: ""
date: 2026-12-03
lastmod: 2026-12-03
draft: false
weight: 825
toc: true
seo:
  title: ""
  description: "OBO ontologies built from the Allen Institute brain atlas StructureGraphs — MBA, DMBA, HBA, DHBA and PBA — mapped to Uberon and harmonised by HOMBA."
  canonical: ""
  noindex: false
---

Brain cell atlases are annotated against brain parcellations — and the major parcellations in use come from the Allen Institute's brain atlases. Those parcellations ship as *StructureGraphs*: nested region hierarchies, each with its own identifiers, maintained separately for each species and developmental stage.

That is a problem for data integration. A region named in a mouse atlas and the corresponding region in a human atlas have no formal relationship, so annotations made against different atlases cannot be compared, queried together, or linked to the wider body of anatomy, phenotype and expression data that uses [Uberon](/team/projects/uberon/).

We address this in two steps:

1. **Ontologise each StructureGraph** as a standard OBO ontology, giving every region a resolvable identifier, a place in a well-formed class hierarchy, and a stable release process.
2. **Map each one to Uberon**, so that regions in different atlases are connected through a shared cross-species anatomical framework — and so that atlas annotations inherit everything Uberon already connects to.

These ontologies are developed and released under the [brain-bican](https://github.com/brain-bican) GitHub organisation as part of our work with the [BRAIN Initiative Cell Atlas Network](https://www.portal.brain-bican.org/), and are built with the [Ontology Development Kit](https://github.com/INCATools/ontology-development-kit).

## The atlas ontologies

| Ontology | Scope | Links |
| --- | --- | --- |
| **MBA** — Mouse Brain Atlas ontology | Adult mouse brain parcellation (Allen Mouse Brain Atlas / CCFv3) | [GitHub](https://github.com/brain-bican/mouse_brain_atlas_ontology) · [OLS](https://www.ebi.ac.uk/ols4/ontologies/mba) |
| **DMBA** — Developing Mouse Brain Atlas ontology | Mouse brain across developmental stages | [GitHub](https://github.com/brain-bican/developing_mouse_brain_atlas_ontology) · [OLS](https://www.ebi.ac.uk/ols4/ontologies/dmba) |
| **HBA** — Human Brain Atlas ontology | Adult human brain parcellation | [GitHub](https://github.com/brain-bican/human_brain_atlas_ontology) · [OLS](https://www.ebi.ac.uk/ols4/ontologies/hba) |
| **DHBA** — Developing Human Brain Atlas ontology | Human brain across prenatal development | [GitHub](https://github.com/brain-bican/developing_human_brain_atlas_ontology) · [OLS](https://www.ebi.ac.uk/ols4/ontologies/dhba) |
| **PBA** — Primate Brain Atlas ontology | Non-human primate brain parcellation *(draft)* | [GitHub](https://github.com/brain-bican/primate_brain_atlas_ontology) |

Each is an application ontology: the ontologised StructureGraph combined with its mapping into Uberon, released as OWL and available through `purl.brain-bican.org`.

## HOMBA — harmonising across atlases

Mapping each atlas to Uberon individually gets you interoperability only as far as Uberon's own coverage reaches. Brain parcellations are finer-grained than Uberon in many places, and different atlases divide the same territory differently — so a shared mapping target is not by itself enough to say whether two regions are the same thing.

The **Harmonized Ontology of Mammalian Brain Anatomy (HOMBA)** is the layer that addresses this directly: a harmonisation of mammalian brain anatomy across species and across atlases, providing the comparative structure needed to relate regions that no single source atlas defines in common terms.

**Explore:** [GitHub](https://github.com/brain-bican/harmonized_ontology_of_mammalian_brain_anatomy_ontology) · [OLS](https://www.ebi.ac.uk/ols4/ontologies/homba)

## Why it matters

- **Cell type annotation** — brain cell types in the [Cell Ontology](/team/projects/cell-ontology/) and in our [cell-type taxonomies](/team/projects/taxonomies/) are defined partly by where they are. Ontologised parcellations give those definitions a formal anatomical anchor rather than a free-text region name.
- **Cross-species comparison** — relating mouse, primate and human cell atlases depends on being able to relate the regions they were sampled from.
- **Spatial data** — spatial transcriptomics and imaging data registered to an atlas inherit that atlas's region labels; ontologising those labels makes the resulting annotations queryable alongside everything else.

## Related

- [Uberon](/team/projects/uberon/) — the cross-species anatomy ontology these are mapped into.
- [Cell-type taxonomies](/team/projects/taxonomies/) — the brain cell-type taxonomies annotated against these parcellations.
- [Cell Ontology](/team/projects/cell-ontology/) — where brain cell types are formally defined.
