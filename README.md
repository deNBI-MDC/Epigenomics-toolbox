# Epigenomics Toolbox

The Epigenomics Toolbox is a collection of bioinformatics tools for the analysis of chromatin and transcription factor data, developed at the Max Delbrück Center in Berlin.

This repository is an overview: the tools themselves live in their own repositories, linked below. It is part of the [de.NBI](https://www.denbi.de/) service catalogue.

## Key benefits

- **Accurate peak calling across assays:** for ChIP-seq, ATAC-seq, DNase-seq and CUT&Tag data, for both histone modifications and transcription factor interactions, with accurate peak boundaries.
- **Integration across replicates:** peaks can be called jointly across multiple tracks, such as replicates.

## Tools

### Peak calling

- **[JAMM](https://github.com/ohlerlab/JAMM):** A versatile peak finder for ChIP-seq, ATAC-seq, DNase-seq and CUT&Tag data, for both histone modifications and transcription factor interactions, with the option to integrate across multiple tracks (e.g. replicates).

## Which tool for which question

| I want to... | My data | Tool |
|---|---|---|
| Call peaks, with accurate boundaries, for histone modifications or transcription factor binding, optionally integrating replicates | ChIP-seq, ATAC-seq, DNase-seq, CUT&Tag | [JAMM](https://github.com/ohlerlab/JAMM) |

## Typical workflows

- **Peak calling with replicates:** align the sequencing reads of each replicate to the genome, then call peaks with JAMM, which can integrate the replicates.

## Getting started

| Tool | Installation | Documentation |
|---|---|---|
| JAMM | `conda install -c conda-forge -c bioconda jamm` ([Bioconda](https://anaconda.org/channels/bioconda/packages/jamm/overview)) | [Repository](https://github.com/ohlerlab/JAMM) |

## Publications

| Tool | Reference |
|---|---|
| JAMM | Ibrahim, Lacadie & Ohler, Bioinformatics 2015. [10.1093/bioinformatics/btu568](https://doi.org/10.1093/bioinformatics/btu568) |

Please cite the publication of each tool you use. JAMM is also listed in [bio.tools](https://bio.tools/jamm).

## Terms of use and licenses

This repository is an overview page: it contains descriptions and links only. Each tool is developed in its own repository and is released under its own license, so please check the `LICENSE` file of each tool repository before reusing the code.

| Tool | License |
|---|---|
| [JAMM](https://github.com/ohlerlab/JAMM) | GPL-3.0 |

Please cite the publications listed above when you use a tool.

## Target audience

The Epigenomics Toolbox is designed for researchers in the fields of molecular biology, bioinformatics, and computational biology who analyze chromatin and transcription factor data, such as histone modifications, transcription factor binding and open chromatin.

## de.NBI service

<a href="https://www.denbi.de/"><img src="img/denbi-logo-color.svg" alt="de.NBI logo" width="220"></a>

The Epigenomics Toolbox is a de.NBI service. Please help us improve by taking our short [user survey](https://www.surveymonkey.de/r/denbi-service?sc=rbc&tool=epigenomics-toolbox).

## Maintainers and contact

Maintained by the Ohler lab, Berlin Institute for Medical Systems Biology (BIMSB), Max Delbrück Center for Molecular Medicine in the Helmholtz Association: <https://ohlerlab.mdc-berlin.de>

To suggest a tool, or to report a broken link or a wrong description, please [open an issue](https://github.com/deNBI-MDC/Epigenomics-toolbox/issues) in this repository. For questions about a specific tool, please use the issue tracker of that tool's repository.
