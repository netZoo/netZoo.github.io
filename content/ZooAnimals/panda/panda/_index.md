---
title: "PANDA"
date: 2019-07-02T08:50:52-04:00
draft: false
hidden: false
description: 'PANDA is a method for estimating bipartite gene regulatory networks (GRNs) consisting of two types of nodes: transcription factors (TFs) and genes. An edge between TF i and gene j indicates that gene j is regulated by TF i. The edge weight represents the strength of evidence for this regulatory relationship obtained by integrating three types of biological data: gene expression data, protein-protein interaction (PPI) data, and transcription factor binding motif (TFBM) data. PANDA is an iterative approach that begins with a seed GRN estimated from TFBMs and uses message passing between data types to refine the seed network to a final GRN that is consistent with the information contained in gene expression, PPI, and TFBM data.'
---

{{< rawhtml >}}
<script type='text/javascript' src='https://d1bxh8uas1mnw7.cloudfront.net/assets/embed.js'></script>
{{< /rawhtml >}}
{{< rawhtml >}}
<div data-badge-popover="right" data-badge-type="donut" data-doi="10.1371/journal.pone.0064832" data-hide-no-mentions="true" class="altmetric-embed"></div>
{{< /rawhtml >}}
### Reference

Passing Messages between Biological Networks to Refine Predicted Interactions. 

Kimberly Glass, Curtis Huttenhower, John Quackenbush, Guo-Cheng Yuan

Plos One

[doi.org/10.1371/journal.pone.0064832](https://www.ncbi.nlm.nih.gov/pubmed/23741402)

### Abstract

Regulatory network reconstruction is a fundamental problem in computational biology. There are significant limitations to such reconstruction using individual datasets, and increasingly people attempt to construct networks using multiple, independent datasets obtained from complementary sources, but methods for this integration are lacking. We developed PANDA (Passing Attributes between Networks for Data Assimilation), a message-passing model using multiple sources of information to predict regulatory relationships, and used it to integrate protein-protein interaction, gene expression, and sequence motif data to reconstruct genome-wide, condition-specific regulatory networks in yeast as a model. The resulting networks were not only more accurate than those produced using individual data sets and other existing methods, but they also captured information regarding specific biological mechanisms and pathways that were missed using other methodologies. PANDA is scalable to higher eukaryotes, applicable to specific tissue or cell type data and conceptually generalizable to include a variety of regulatory, interaction, expression, and other genome-scale data. An implementation of the PANDA algorithm is available at www.sourceforge.net/projects/panda-net.

### Implementation

[netZooR](https://github.com/netZoo/netZooR), [netZooPy](https://github.com/netZoo/netZooPy), [netZooM](https://github.com/netZoo/netZooM), [netZooC](https://github.com/netZoo/netZooC)

### Netbook tutorials

The following [netbooks](https://netbooks.networkmedicine.org) use PANDA:

- netZooR:

	- [Building PANDA and LIONESS Regulatory Networks from GTEx Gene Expression Data in R](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/ApplicationinGTExData.ipynb)

	- [Building PANDA Regulatory Networks from GTEx Gene Expression Data in R](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/panda_gtex_tutorial_server.ipynb)

	- [Finding drug candidates to reverse Lung Adenocarcinoma (LUAD)-induced gene regulation disruption using TCGA](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/Finding_drugs_for_LUAD.ipynb)

	- [Differential gene targeting of pancreatic cancer subtypes](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/lioness_tcga_targeting_netbook.ipynb)

	- [Sex differences in lung adenocarcinoma](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/sex_differences_LUAD.ipynb)

	- [Generating 26 cancer gene regulatory network using TCGA datasets](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/tcga_networks.ipynb)

	- [Building and analyzing enhancer-driven TF-gene regulatory networks PANDA and LIONESS](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/maize_genome.ipynb)

	- [Comparing state-specific PANDA networks using pandaR](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/pandaR.ipynb)

	- [Estimating state transition in yeast cell cycle using MONSTER](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/MONSTER.ipynb)

	- [Uncovering gene regulation in Mycobacterium Tuberculosis using netZooR](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/ApplicationwithTBdataset.ipynb)

	- [Using netZooR to find associations between colon cancer and obesity](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/netZooR_tutorial_coloncancer.ipynb)

- netZooPy:

	- [Controlling the variance of PANDA networks](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/Controlling_The_Variance_Of_PANDA_Networks.ipynb)

	- [Benchmarking motif networks for the reconstruction of kidney cancer regulatory network](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/continuous_motif_priors_KRCC.ipynb)

	- [Up and running with PANDA and netZooPy](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/Up_and_running_with_PANDA_and_netZooPy.ipynb)

	- [Building single-sample regulatory networks using LIONESS and netZooPy](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/Building_single-sample_regulatory_networks_using_LIONESS_and_netZooPy.ipynb)

	- [Running Panda and Lioness using the Graphical Processing Unit (GPU)](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/gpuPanda_tutorial.ipynb)


