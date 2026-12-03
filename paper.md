---
title: 'Diana: a WebAssembly-powered web application for exploring and analysing transposon-insertion sequencing data'
tags:
  - bioinformatics
  - genomics
  - transposon-insertion sequencing
  - TraDIS
  - WebAssembly
  - webR
authors:
  - name: Wytamma Wirth
    affiliation: [1, 2]
  - name: Alexandra L. Krause
    affiliation: 1
  - name: Adrianna M. Turner
    affiliation: 1
  - name: Louise Judd
    affiliation: [1, 2]
  - name: Glen P. Carter
    affiliation: 1
  - name: Ryan R. Wick
    affiliation: [1, 2]
  - name: Ian R. Monk
    affiliation: 1
  - name: Timothy P. Stinear
    affiliation: [1, 2]
  - name: Torsten Seemann
    affiliation: [1, 2, 3]
affiliations:
  - name: Department of Microbiology and Immunology, University of Melbourne, at the Peter Doherty Institute for Infection and Immunity, Victoria, Australia
    index: 1
  - name: Centre for Pathogen Genomics, The University of Melbourne, Parkville, Victoria, Australia
    index: 2
  - name: Microbiological Diagnostic Unit Public Health Laboratory, The Peter Doherty Institute for Immunity & Infection, at the University of Melbourne, Parkville, Victoria, Australia
    index: 3
date: 3 December 2026
bibliography: paper.bib
---

# Summary

Transposon-insertion sequencing (TIS) methods such as TraDIS, Tn-Seq, INSeq, and
HITS combine random transposon mutagenesis with high-throughput sequencing of
insertion sites to study gene function across a bacterial genome
[@krause2025]. Mutants carrying insertions in genes required for growth or survival
under a given condition are depleted from the library, so a single experiment can
identify essential genes, virulence factors, and determinants of antibiotic resistance
or environmental persistence.

Diana is a browser-based application for exploring and analysing TIS data. We
developed it alongside our Nanopore-based TraDIS pipeline and used it in that
study [@krause2025]. Diana is built with SvelteKit and WebAssembly (Wasm).
Genomic indexing with samtools, bgzip, and tabix runs in the browser through
biowasm [@biowasm], and differential gene essentiality testing with edgeR
[@robinson2010edger] runs through webR [@webr]. Diana uses IGV.js [@igvjs] for
insertion tracks and annotations and Plotly for summary figures.

Users drag insertion counts (WIG or plot format), genome annotations (GenBank or
GFF3), and optionally a reference sequence (FASTA) onto the application. Files are
read locally in the browser and are never uploaded. Diana provides five views: a data
table, a filterable annotations table, an interactive genome browser showing
per-strand insert counts alongside gene annotations, an insertion-index plot for
detecting chromosomal location bias, and a differential analysis view that runs the
Bio-Tradis essentiality algorithm and presents the results as a volcano plot with an
interactive, exportable results table.

Diana is open source under the MIT licence and freely available at
<https://diana.cpg.org.au/>, with source code on
[GitHub](https://github.com/Wytamma/diana) and documentation at
[diana.cpg.org.au/docs](https://diana.cpg.org.au/docs/).

# Statement of need

TIS is now routine in bacterial genetics, and it is increasingly applied outside
dedicated bioinformatics groups: in clinical microbiology, in teaching laboratories,
and by researchers who lack local compute infrastructure. Analysis, however, still
assumes a Linux workstation or a locally installed graphical application. Users must
install a Perl or Python toolchain and its R dependencies, learn command-line
workflows, and copy sequencing data onto the machine running the analysis. Each of
these steps is a barrier: managed computers often forbid installations, collaborating
labs must reproduce the same software stack, and data from sensitive clinical isolates
must move between machines before analysis can begin.

Diana requires only a modern web browser. No installation is needed, and genomic
data never leave the user's computer. This is useful for public health and
surveillance work with data-sharing restrictions and for laboratory courses where
students cannot install software.

# State of the field

Several tools address TIS analysis. The TraDIS toolkit [@barquist2016tradis] and its
Bio-Tradis component provide command-line pipelines in Perl and R for mapping
insertion sites, counting insertions per feature, and testing gene essentiality with
edgeR [@robinson2010edger]. TRANSIT [@dejesus2013transit] offers a Java desktop
application with a graphical interface for Tn-Seq experiments. Both tools require
local installation and runtime dependencies.

Diana runs the same edgeR-based essentiality test in the browser. To our
knowledge, no other TIS analysis tool runs entirely in the browser. Diana adds file
parsers and analysis views around existing tools [@webr, @igvjs, @biowasm].

# Software design

Diana delivers the entire application, including its analysis engine, as static
files. The frontend is written in Svelte with
SvelteKit and built using the static adapter, so a deployment is a directory of HTML,
JavaScript, and Wasm assets that can be served from GitHub Pages, an institutional web
server, or a content delivery network. There is no application server, no database,
and no user authentication.

The analysis engine is R. webR compiles the R interpreter and its packages to Wasm;
Diana boots webR lazily when differential analysis is requested, passes per-feature
insertion count tables into R, and runs the Bio-Tradis algorithm, which fits a
negative binomial generalised linear model with edgeR [@robinson2010edger] and returns
log fold-changes, p-values, and adjusted p-values to the JavaScript layer. Using
the same R code keeps results comparable with command-line workflows.

Genome browsing is delegated to IGV.js [@igvjs], which renders insertion tracks as
per-strand bar charts over the reference sequence and gene annotations
(Figure 1). WIG and plot files are parsed in the browser before track construction,
and GenBank and GFF3 annotations become IGV feature tracks. Insertion-index plots and
volcano plots are drawn with Plotly, and result tables provide sorting, filtering, and
CSV export.

![The Diana genome browser showing four TraDIS libraries of *Enterococcus faecium*
across a 48 kb window. Forward-strand insert counts are drawn above each track axis
and reverse-strand counts below, with gene annotations in the bottom track. The bias
and gene-essentiality views are described in the
[documentation](https://diana.cpg.org.au/docs/) and the application is available at
[diana.cpg.org.au](https://diana.cpg.org.au/).](docs/images/tracks.png)

Running the analysis in the browser avoids installation and keeps data local, but
limits the analysis to the memory available to a browser tab and is slower than
native R. TIS count data are small relative to raw sequencing data, and
essentiality testing uses per-gene counts rather than per-position counts.

# Research impact statement

Diana is the analysis platform of the Krause et al. (2025) study, which used
Nanopore-based TraDIS to characterise *Enterococcus faecium* and relied on Diana for
insert-count exploration, chromosomal bias inspection, and differential gene
essentiality testing [@krause2025]. In that work, comparing control and
vancomycin-treated libraries with Diana identified the vancomycin-resistance gene
cluster as depleted of insertions under treatment, consistent with its requirement for
growth in the presence of vancomycin. The application is publicly hosted and linked
from our TraDIS pipeline documentation.

Diana shows how existing Wasm tools can support a bioinformatics workflow on a
static site without an application server or local installation.

# AI usage disclosure

Generative AI tools were not used to write the software or its documentation. An AI
coding assistant was used to draft and edit the text of this manuscript; all statements
about the software, its design, and the cited literature were reviewed and verified by
the authors.

# Acknowledgements

We thank the developers of the open-source projects on which Diana builds: webR,
IGV.js, edgeR, biowasm, and Bio-Tradis.

# References
