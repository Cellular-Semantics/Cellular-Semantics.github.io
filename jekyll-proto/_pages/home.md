---
title: "Home"
permalink: /
layout: page
---

We use agentic AI and semantic technologies to support cell atlas annotation,
interpretation and analysis.

<div class="callout" markdown="0">
<p class="callout-title"><span class="callout-icon">&#128227;</span> Virtual Fly Brain wins £2.9M from Wellcome</p>
<p>A <a href="https://informatics.ed.ac.uk/news/latest-news/virtual-fly-brain-set-to-expand-into-new-territory-with-comparative-brain-research">£2.9 million Wellcome award</a>
will build the next generation of <a href="/team/projects/virtual-fly-brain/">Virtual Fly Brain</a>,
taking it beyond <em>Drosophila</em> into comparative brain research. Led by Professor
Douglas Armstrong at the University of Edinburgh, with co-investigators at Edinburgh
and the University of Cambridge. The grant begins on 1 April 2027.
<strong>David Osumi-Sutherland is a co-investigator from the start and will lead the
project's agentic AI development</strong>, joining Edinburgh in July 2027.</p>
<p>The platform will bring together all major fruit fly connectomes and host the first
brain connectome for <em>Aedes aegypti</em>, the mosquito that spreads dengue and Zika.
It adds a natural-language assistant for querying the data in plain English and other
languages, and a redesigned 3D interface. VFB today carries 19 connectomes and sees
more than 60,000 sessions a month.</p>
</div>

<div class="callout" markdown="0">
<p class="callout-title"><span class="callout-icon">&#128227;</span> Recent news</p>
<p>We are part of <a href="/blog/os4science-uberon-grant/"><em>Uberon: Powering the Anatomical Renaissance</em></a>,
a 2026 <a href="https://os4science.org/">Open Source for Science Fund</a> award to build
human-governed agentic curation for <a href="/team/projects/uberon/">Uberon</a> and the
<a href="/team/projects/cell-ontology/">Cell Ontology</a>.</p>
<p>The <a href="/blog/cl-release-2026-11/">Cell Ontology release of 13 November 2026</a>
added 360 cell types — and for the first time a substantial share of the editorial work
was done by an <a href="/team/projects/agentic-workflows/">evidence-grounded curation agent</a>.</p>
</div>

Part of the Wellcome Sanger Institute's [Cellular Genomics Programme](https://www.sanger.ac.uk/programme/cellular-genomics/),
the **Cellular Semantics** team builds ontologies, standards and AI-driven tools
that help biologists and databases agree on **what cell types are**, describe
them consistently, and connect them to the data and evidence behind them.

We develop and curate the [**Cell Ontology**](/team/projects/cell-ontology/) —
the community standard vocabulary of cell types used across single-cell and
spatial atlases — and are major contributors to the [**Uberon**](/team/projects/uberon/)
anatomy ontology. Around these we build [**agentic AI workflows**](/team/projects/agentic-workflows/),
[**standards**](/team/projects/standards-and-tools/) for recording annotation
evidence, and data-driven [**taxonomies**](/team/projects/taxonomies/) of brain
cell types.

In July 2026 we ran [*Cell Type Knowledge in the Age of Foundation Models and Agentic AI*](https://cellular-semantics.github.io/ICBO_2026_workshop/),
a workshop at ICBO 2026 in Washington DC.

## Cell types in place

[**evidencell**](/team/projects/agentic-workflows/) triangulates what is known
about a cell type. Rather than relying on any single line of evidence, it brings
spatial domain calling, marker expression, neurotransmitter identity and
annotation transfer to bear on the same question, and only commits to a mapping
when they agree.

Take the anterodorsal thalamic nucleus (AD) excitatory projection neuron.
evidencell's domain calling placed the Whole Mouse Brain cell set
*2614 AD Serpinb7 Glut_1* in the CCF AD domain; markers, neurotransmitter
identity and annotation transfer independently agreed.

<p class="fig-links"><a href="https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL:4301071">CL:4301071</a><span class="sep">&middot;</span><span class="term-label">2614 AD Serpinb7 Glut_1</span></p>

<!-- TODO: restore the four figure cards (AD, TRN, Purkinje, dLGN) from the
     evidencell slides, each with its CL term and ABC Atlas deep link. The
     source images were lost with the original prototype and need re-exporting
     from the slide deck. -->
