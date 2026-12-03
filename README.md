# Epigenomics Toolbox

The Epigenomics Toolbox is a collection of bioinformatics tools for the analysis of chromatin, DNA methylation and multi-omics data, developed at the Max Delbrück Center in Berlin.

This repository is an overview: the tools themselves live in their own repositories, linked below. It is part of the [de.NBI](https://www.denbi.de/) service catalogue.

## Key benefits

- **Accurate peak calling across assays:** for ChIP-seq, ATAC-seq, DNase-seq and CUT&Tag data, for both histone modifications and transcription factor interactions, with accurate peak boundaries and the option to integrate across replicates.
- **DNA methylation analysis:** from methylation calls to differential methylation, sample clustering and annotation.
- **Interpretable multi-omics integration:** deep learning and classical models to predict clinical and preclinical outcomes from bulk multi-omics data.

## Tools

### Peak calling

- **[JAMM](https://github.com/ohlerlab/JAMM):** A versatile peak finder for ChIP-seq, ATAC-seq, DNase-seq and CUT&Tag data, for both histone modifications and transcription factor interactions, with the option to integrate across multiple tracks (e.g. replicates).

### DNA methylation

- **[methylKit](https://github.com/al2na/methylKit):** An R package for DNA methylation analysis and annotation from high-throughput bisulfite sequencing.

### Multi-omics integration

- **[flexynesis](https://github.com/BIMSBbioinfo/flexynesis):** A deep learning toolkit for interpretable integration of bulk multi-omics data and prediction of (pre-)clinical outcomes, supporting regression, classification and survival modeling.

## Which tool for which question

| I want to... | My data | Tool |
|---|---|---|
| Call peaks, with accurate boundaries, for histone modifications or transcription factor binding, optionally integrating replicates | ChIP-seq, ATAC-seq, DNase-seq, CUT&Tag | [JAMM](https://github.com/ohlerlab/JAMM) |
| Analyze DNA methylation: summarize, cluster, find differentially methylated bases or regions, and annotate them | Bisulfite sequencing (e.g. Bismark alignments) | [methylKit](https://github.com/al2na/methylKit) |
| Integrate several omics layers to predict clinical or preclinical outcomes | Bulk multi-omics | [flexynesis](https://github.com/BIMSBbioinfo/flexynesis) |

## Typical workflows

- **Peak calling with replicates:** align the sequencing reads of each replicate to the genome, then call peaks with JAMM, which can integrate the replicates.
- **DNA methylation:** align bisulfite-sequencing reads (for example with Bismark), then analyze the methylation calls with methylKit.
- **Outcome prediction from multi-omics data:** provide one or more omics layers and the outcome of interest to flexynesis to train and evaluate models for regression, classification or survival.

## Getting started

| Tool | Installation | Documentation |
|---|---|---|
| JAMM | `conda install -c conda-forge -c bioconda jamm` ([Bioconda](https://anaconda.org/channels/bioconda/packages/jamm/overview)) | [Repository](https://github.com/ohlerlab/JAMM) |
| methylKit | In R: `BiocManager::install("methylKit")` | [Repository](https://github.com/al2na/methylKit) |
| flexynesis | `pip install flexynesis` (Python 3.11 or later) | [Repository](https://github.com/BIMSBbioinfo/flexynesis) |

## Publications

| Tool | Reference |
|---|---|
| JAMM | Ibrahim, Lacadie & Ohler, Bioinformatics 2015. [10.1093/bioinformatics/btu568](https://doi.org/10.1093/bioinformatics/btu568) |
| methylKit | Akalin et al., Genome Biology 2012. [10.1186/gb-2012-13-10-r87](https://doi.org/10.1186/gb-2012-13-10-r87) |
| flexynesis | Uyar et al., Nature Communications 2025. [10.1038/s41467-025-63688-5](https://doi.org/10.1038/s41467-025-63688-5) |

Please cite the publication of each tool you use. JAMM is also listed in [bio.tools](https://bio.tools/jamm).

## Terms of use and licenses

This repository is an overview page: it contains descriptions and links only. Each tool is developed in its own repository and is released under its own license, so please check the `LICENSE` file of each tool repository before reusing the code.

| Tool | License |
|---|---|
| [JAMM](https://github.com/ohlerlab/JAMM) | GPL-3.0 |
| [methylKit](https://github.com/al2na/methylKit) | See the repository |
| [flexynesis](https://github.com/BIMSBbioinfo/flexynesis) | PolyForm Noncommercial 1.0.0 (please contact the authors for commercial use) |

Please cite the publications listed above when you use a tool.

## Target audience

The Epigenomics Toolbox is designed for researchers in the fields of molecular biology, bioinformatics, and computational biology who analyze chromatin, DNA methylation and multi-omics data, such as histone modifications, transcription factor binding, open chromatin and molecular markers of clinical outcomes.

## de.NBI service

<a href="https://www.denbi.de/"><img src="img/denbi-logo-color.svg" alt="de.NBI logo" width="220"></a>

The Epigenomics Toolbox is a de.NBI service. Please help us improve by taking our short [user survey](https://www.surveymonkey.de/r/denbi-service?sc=rbc&tool=epigenomics-toolbox).

## Maintainers and contact

Maintained at the Berlin Institute for Medical Systems Biology (BIMSB), Max Delbrück Center for Molecular Medicine in the Helmholtz Association:

- **Ohler lab** (JAMM): <https://ohlerlab.mdc-berlin.de>
- **Akalin lab**, Bioinformatics and Omics Data Science Platform (methylKit, flexynesis): <https://bioinformatics.mdc-berlin.de>

To suggest a tool, or to report a broken link or a wrong description, please [open an issue](https://github.com/deNBI-MDC/Epigenomics-toolbox/issues) in this repository. For questions about a specific tool, please use the issue tracker of that tool's repository.
