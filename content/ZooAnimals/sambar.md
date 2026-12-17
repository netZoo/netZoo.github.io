---
title: "SAMBAR"
date: 2019-01-02T08:50:52-04:00
draft: false
---

{{< rawhtml >}}
<script type='text/javascript' src='https://d1bxh8uas1mnw7.cloudfront.net/assets/embed.js'></script>
{{< /rawhtml >}}
{{< rawhtml >}}
<div data-badge-popover="right" data-badge-type="donut" data-doi="10.1038/s41416-018-0109-7" data-hide-no-mentions="true" class="altmetric-embed"></div>
{{< /rawhtml >}}
### Reference

Cancer subtype identification using somatic mutation data. 

Marieke Lydia Kuijjer, Joseph Nathaniel Paulson, Peter Salzman, Wei Ding, and John Quackenbush

British Journal of Cancer

[doi.org/10.1038/s41416-018-0109-7](https://www.nature.com/articles/s41416-018-0109-7)

### Abstract

Background:
With the onset of next-generation sequencing technologies, we have made great progress in identifying recurrent mutational drivers of cancer. As cancer tissues are now frequently screened for specific sets of mutations, a large amount of samples has become available for analysis. Classification of patients with similar mutation profiles may help identifying subgroups of patients who might benefit from specific types of treatment. However, classification based on somatic mutations is challenging due to the sparseness and heterogeneity of the data.

Methods:
Here we describe a new method to de-sparsify somatic mutation data using biological pathways. We applied this method to 23 cancer types from The Cancer Genome Atlas, including samples from 5805 primary tumours.

Results:
We show that, for most cancer types, de-sparsified mutation data associate with phenotypic data. We identify poor prognostic subtypes in three cancer types, which are associated with mutations in signal transduction pathways for which targeted treatment options are available. We identify subtype–drug associations for 14 additional subtypes. Finally, we perform a pan-cancer subtyping analysis and identify nine pan-cancer subtypes, which associate with mutations in four overarching sets of biological pathways.

Conclusions:
This study is an important step toward understanding mutational patterns in cancer.

### Implementation

[netZooR](https://github.com/netZoo/netZooR), [netZooPy](https://github.com/netZoo/netZooPy)

### Netbook tutorials

The following [netbooks](https://netbooks.networkmedicine.org) use SAMBAR:

- netZooR:

    - [Gene regulatory network analysis in Glioblastoma](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/gbm_pd1.ipynb)

    - [SAMBAR: Subtyping Agglomerated Mutations By Annotation Relations](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooR/SAMBAR.ipynb)

- netZooPy:

	- [Identifying mutation networks using SAMBAR](https://github.com/netZoo/netbooks/blob/main/netbooks/netZooPy/sambar_tutorial.ipynb)
