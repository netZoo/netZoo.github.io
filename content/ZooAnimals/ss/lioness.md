---
aliases: ["/zooanimals/lioness/"]
title: "LIONESS"
date: 2019-06-02T08:50:52-04:00
draft: false
description: "LIONESS is a flexible method for single-sample network integration. The machinery behind LIONESS is a leave-one-out approach. To construct a single-sample network for sample 
i, a first network is estimated on the full dataset and a second network is estimated on the dataset with sample i 
 withheld. The single-sample network is then estimated based on the difference between these two networks. Any method that can be used to estimate a network can be used with LIONESS to estimate single-sample networks. Two common use cases are the use of LIONESS to generate single-sample GRNs based on PANDA and the use of LIONESS to generate single-sample Pearson correlation networks."
---

{{< rawhtml >}}
<script type='text/javascript' src='https://d1bxh8uas1mnw7.cloudfront.net/assets/embed.js'></script>
{{< /rawhtml >}}
{{< rawhtml >}}
<div data-badge-popover="right" data-badge-type="donut" data-doi="10.1016/j.isci.2019.03.021" data-hide-no-mentions="true" class="altmetric-embed"></div>
{{< /rawhtml >}}
### Reference

Estimating Sample-Specific Regulatory Networks. 

Marieke Lydia Kuijjer, Matthew George Tung, Guo Cheng Yuan, John Quackenbush, Kimberly Glass

iScience

[doi.org/10.1016/j.isci.2019.03.021](https://www.sciencedirect.com/science/article/pii/S2589004219300872)

### Abstract

Biological systems are driven by intricate interactions among molecules. Many methods have been developed that draw on large numbers of expression samples to infer connections between genes (or their products). The result is an aggregate network representing a single estimate for the likelihood of each interaction, or “edge,” in the network. Although informative, aggregate models fail to capture population heterogeneity. Here we propose a method to reverse engineer sample-specific networks from aggregate networks. We demonstrate our approach in several contexts, including simulated, yeast microarray, and human lymphoblastoid cell line RNA sequencing data. We use these sample-specific networks to study changes in network topology across time and to characterize shifts in gene regulation that were not apparent in the expression data. We believe that generating sample-specific networks will greatly facilitate the application of network methods to large, complex, and heterogeneous multi-omic datasets, supporting the emerging field of precision network medicine.

### Implementation

[netZooR](https://github.com/netZoo/netZooR), [netZooPy](https://github.com/netZoo/netZooPy), [netZooM](https://github.com/netZoo/netZooM)

### Netbook tutorials

The following [netbooks](https://netbooks.networkmedicine.org) use LIONESS:

- netZooR:

	- [Building PANDA and LIONESS Regulatory Networks from GTEx Gene Expression Data in R](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/ApplicationinGTExData.ipynb)

	- [Comparing LIONESS Regulatory Networks using limma](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/lioness_limma_tutorial_server.ipynb)

	- [Differential gene targeting of pancreatic cancer subtypes](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/lioness_tcga_targeting_netbook.ipynb)

	- [Building and analyzing enhancer-driven TF-gene regulatory networks PANDA and LIONESS](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/maize_genome.ipynb)

	- [Uncovering gene regulation in Mycobacterium Tuberculosis using netZooR](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/ApplicationwithTBdataset.ipynb)

	- [Using netZooR to find associations between colon cancer and obesity](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/netZooR_tutorial_coloncancer.ipynb)

- netZooPy:

	- [Building single-sample regulatory networks using LIONESS and netZooPy](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/Building_single-sample_regulatory_networks_using_LIONESS_and_netZooPy.ipynb)

	- [Running Panda and Lioness using the Graphical Processing Unit (GPU)](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/gpuPanda_tutorial.ipynb)
