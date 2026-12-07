---
title: "Uberon: Powering the Anatomical Renaissance"
slug: "os4science-uberon-grant"
description: "The Open Source for Science Fund has awarded Uberon: Powering the Anatomical Renaissance — a project to build human-governed agentic curation for Uberon and the Cell Ontology. David Osumi-Sutherland is a co-lead."
summary: "A 2026 Open Source for Science Fund award to sustain Uberon and the Cell Ontology through human-governed agentic curation — led by Melissa Haendel, with David Osumi-Sutherland as co-lead."
date: 2026-11-25
lastmod: 2026-12-03
draft: false
weight: 50
categories: ["News"]
tags: ["Uberon", "Cell Ontology", "funding", "agentic AI", "open source"]
contributors: []
pinned: true
homepage: false
seo:
  title: ""
  description: "Open Source for Science Fund award: Uberon: Powering the Anatomical Renaissance, with the Sanger Cellular Semantics team as co-lead."
  canonical: ""
  noindex: false
---

We are part of [**Uberon: Powering the Anatomical Renaissance**](https://os4science.org/grant/uberon-powering-the-anatomical-renaissance/), a 2026 award from the [Open Source for Science Fund](https://os4science.org/) under its *Foundational Libraries and Ecosystem Initiatives* track.

The project sets out to build a trusted, human-governed agentic curation system that sustains [Uberon](/team/projects/uberon/) and the [Cell Ontology](/team/projects/cell-ontology/), and links anatomy to evidence-backed cell context and molecularly informed atlases.

## Who's involved

- **Melissa Haendel** (lead) — University of North Carolina at Chapel Hill
- **Jim Balhoff** (co-lead) — University of North Carolina at Chapel Hill
- **Chris Mungall** (co-lead) — Lawrence Berkeley National Laboratory
- **David Osumi-Sutherland** (co-lead) — Wellcome Sanger Institute

## Why this matters

Uberon and the Cell Ontology are infrastructure. Uberon underpins the Gene Ontology, the Human Phenotype Ontology and Mondo, and is the anatomical reference for HuBMAP, the Human Cell Atlas, CZ CELLxGENE, ENCODE and Bgee. The Cell Ontology is the required cell type standard for CZ CELLxGENE and is used across HuBMAP, the Human Cell Atlas, BICAN, the Single Cell Expression Atlas, ENCODE and FANTOM5.

Infrastructure of that kind is used far faster than it can be curated by hand. The volume of new cell types and anatomical structures arriving from atlas projects has long outstripped what manual curation can absorb, and the gap is widening — which is precisely the problem our [agentic curation work](/team/projects/agentic-workflows/) exists to address.

The emphasis in this project is on *trusted* and *human-governed*. Agentic curation is only useful for a reference ontology if its output can be audited: every assertion traceable to the evidence it came from, every edit reviewable by the curators responsible for the resource. That is the design principle behind [CLARA](/team/projects/agentic-workflows/), the agent that authored [27 of the 77 merged pull requests](/blog/cl-release-2026-11/) in the November 2026 Cell Ontology release, and it is the principle this award lets us extend from cell types to anatomy.

The project also builds on shared infrastructure the ontology community already depends on — the [Ontology Development Kit](https://github.com/INCATools/ontology-development-kit), which provides build, QC and release tooling for most OBO Foundry ontologies — and takes the agentic curation approach developed for DisMech, an open knowledge base of causal disease mechanisms curated with human-supervised AI agents, as prior art.

## The Open Source for Science Fund

The [Open Source for Science Fund](https://os4science.org/) is a Renaissance Philanthropy initiative and a multi-funder effort, pooling philanthropic, public and industry capital into shared funding opportunities for maintainers of research software. It was built by the team behind the Chan Zuckerberg Initiative's Essential Open Source Software for Science programme, which deployed $58 million across more than 230 projects over six funding cycles since 2019.
