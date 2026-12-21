---
title: "Virtual Fly Brain"
layout: page
permalink: /team/projects/virtual-fly-brain/
description: "Virtual Fly Brain — the Drosophila neuroscience knowledge platform, expanding into comparative brain research under a 2026 Wellcome award."
---

# Virtual Fly Brain

<figure class="page-hero" markdown="0">
<img src="{{ '/images/projects/vfb-jrc2018unisex.jpg' | relative_url }}" alt="Depth-coloured volume rendering of the JRC2018Unisex adult Drosophila brain template, showing the central brain flanked by the two optic lobes" width="1200" height="560" loading="eager">
<figcaption>
<a href="https://www.virtualflybrain.org/reports/VFB_00101567">JRC2018Unisex</a>, the Janelia 2018 unisex averaged adult brain template — the common coordinate framework that everything in VFB is registered onto — with all brain domains painted and shown as a colour-depth MIP. Template and domains are Janelia standards; the <a href="https://github.com/VirtualFlyBrain/DrosAdultBRAINdomains">adult brain domains</a> are CC BY 4.0. Served by <a href="https://virtualflybrain.org/">Virtual Fly Brain</a>.
</figcaption>
</figure>

[**Virtual Fly Brain**](https://virtualflybrain.org/) (VFB) is the community
platform for *Drosophila* neuroscience. It brings together neuron
reconstructions, connectomes, expression patterns and the literature behind
them, all anchored to an expert-curated anatomy ontology, so that a question
about a neuron can be answered with the evidence attached. It currently hosts
19 connectomes contributed by groups worldwide and serves more than 60,000
sessions a month.

**Explore:** [virtualflybrain.org](https://virtualflybrain.org/) · [GitHub](https://github.com/VirtualFlyBrain) · [Drosophila anatomy ontology on OLS](https://www.ebi.ac.uk/ols4/ontologies/fbbt)

## Our part in it

David Osumi-Sutherland has been part of VFB since its early years, and the
platform is built on two pieces of our work:

- **The Drosophila anatomy ontology (FBbt)** — the curated vocabulary of fly
  neuroanatomy that VFB's queries and neuron pages resolve against. The same
  ontology-led approach underpins how we treat
  [cell types](/team/projects/cell-ontology/) elsewhere.
- **[OBASK](/team/projects/standards-and-tools/)** — the toolkit that turns an
  ontology plus linked data into a faceted, queryable knowledge portal. OBASK
  powers VFB, the Allen [Cell Type Knowledge Explorer](https://knowledge.brain-map.org/celltypes),
  and ontology search on the [Cell Annotation Platform](https://celltype.info/).

We have also built natural-language access to VFB. **VFB-MCP** exposes the
platform's expert-curated knowledgebase to language models over the Model
Context Protocol, so a model answers from the curated graph rather than from
recall — the same grounding principle as our
[agentic workflows](/team/projects/agentic-workflows/).

## Beyond Drosophila — a 2026 Wellcome award

In December 2026, VFB was awarded
[£2.9 million by Wellcome](https://informatics.ed.ac.uk/news/latest-news/virtual-fly-brain-set-to-expand-into-new-territory-with-comparative-brain-research)
to build its next generation and take it beyond a single species. The grant
begins on 1 April 2027.

The project is led by Professor Douglas Armstrong at the University of
Edinburgh, with Dr Robbie Court as operational and technical lead. At the
University of Cambridge the co-investigators are Professor Greg Jefferis,
Dr Marta Costa and Dr Philipp Schlegel, alongside Clare Pilgrim, VFB's
Ontology and Curation Lead.

**David Osumi-Sutherland is a co-investigator from the start of the award and
will lead the project's agentic AI development**, joining the University of
Edinburgh in July 2027.

What the next phase will do:

- **Comparative connectomics.** Bring together all major fruit fly connectomes
  in one place, and host the first brain connectome for *Aedes aegypti*, the
  mosquito that spreads dengue and Zika — making it possible to ask which brain
  features are shared across species and which have evolved apart.
- **Towards vertebrates.** Work with the zebrafish community as a first step
  towards supporting vertebrate brain mapping, with the longer-term ambition of
  extending the methods to mammalian brains.
- **Natural-language access.** An AI assistant that lets researchers query
  these datasets in plain English and in several other languages, building on
  the grounding approach behind VFB-MCP.
- **A redesigned 3D interface** for exploring neurons and circuits.
- **Wider access.** Work with researchers in Africa and other low- and
  middle-income countries to broaden use of the platform.
- **Sustainability.** A collaboration with the
  [Global Biodata Coalition](https://globalbiodata.org/) to explore long-term
  funding models for the resource.

## Related

- [Agentic AI workflows](/team/projects/agentic-workflows/) — the grounding and
  evaluation approach the VFB assistant builds on
- [Standards & Tools](/team/projects/standards-and-tools/) — OBASK
- [Publications](/team/publications/) — VFB and *Drosophila* anatomy papers
