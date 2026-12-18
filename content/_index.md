
+++
title = "The network zoo"
+++

# The network zoo

{{< rawhtml >}}

<div align="center">
<!-- Place this tag where you want the button to render. -->
<a class="github-button" href="https://github.com/netZoo/netZooR" data-color-scheme="no-preference: light; light: light; dark: light;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star netZoo/netZooR on GitHub">netZooR</a>
<a class="github-button" href="https://github.com/netZoo/netZooPy" data-color-scheme="no-preference: light; light: light; dark: light;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star netZoo/netZooPy on GitHub">netZooPy</a>
<a class="github-button" href="https://github.com/netZoo/netZooM" data-color-scheme="no-preference: light; light: light; dark: light;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star netZoo/netZooM on GitHub">netZooM</a>
<a class="github-button" href="https://github.com/netZoo/netZooC" data-color-scheme="no-preference: light; light: light; dark: light;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star netZoo/netZooC on GitHub">netZooC</a>
<a class="github-button" href="https://github.com/netZoo/netbooks" data-color-scheme="no-preference: light; light: light; dark: light;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star netZoo/netbooks on GitHub">Netbooks</a>
</div>
{{< /rawhtml >}}

netZoo{R,Py,M,C} is a menagerie of network biology methods. Implementation details and use cases are described in

> The Network Zoo: a multilingual package for the inference and analysis of gene regulatory networks. Ben Guebila et al, 2023. Genome Biology. [doi:10.1186/s13059-023-02877-1](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02877-1)

If you use netZoo, please cite us using the following format:

> We used BLOBFISH (Eicher et al, 2026) as implemented in netZooR v 1.6.1 (Ben Guebila et al, 2023) and R v 4.3.1.

See the following citation [example](https://www.sciencedirect.com/science/article/pii/S2211124720307762) for reference.

A collection of tutorials is hosted on [Netbooks](https://netbooks.networkmedicine.org/), a cloud server that allows users to run code without installing dependencies. It is possible to run these tutorials locally on a computer using [R Markdown](https://netzoo.github.io/netZooR/), [Jupyter notebooks](https://netzoopy.readthedocs.io/en/latest/tutos/index.html), and [MATLAB Live Scripts](https://netzoom.readthedocs.io/en/latest/tutos/index.html).

### netZoo ecosystem

- The software tools are developed in [netZoo](https://github.com/netZoo). [Publication](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02877-1)

- Continuous integration is enabled through [ZooKeeper](https://github.com/netZoo/netZooR/actions) (GitHub Actions).

- A set of networks generated using netZoo methods is hosted in the [GRAND](https://grand.networkmedicine.org) database. [Publication](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkab778/6368528) 

- netZoo tutorials are distributed through bundled hardware and software environments using [Netbooks](https://netbooks.networkmedicine.org). [Publication](https://www.nature.com/articles/s41592-022-01479-2)

- To ask questions or to provide feedback or ideas, please use our community channel for [discussions](https://github.com/netZoo/netZooR/discussions).

- Methods are available as a web interface through [netZooCloud&nbsp;{{< pill >}}beta{{< /pill >}}](https://netzoocloud.networkmedicine.org/).

{{% notice note %}}
For increased reproducibility, please cite these resources (netZoo, GRAND, and Netbooks) along with their version numbers, as we are constantly updating them.
{{% /notice %}}

### Packages

R: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; {{% button href="https://github.com/netZoo/netZooR" icon="fab fa-github" %}}netZooR{{% /button %}}

Python: &nbsp; &nbsp; {{% button href="https://github.com/netZoo/netZooPy" icon="fab fa-github" %}}netZooPy{{% /button %}}

MATLAB: &nbsp; {{% button href="https://github.com/netZoo/netZooM" icon="fab fa-github" %}}netZooM{{% /button %}}

C: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; {{% button href="https://github.com/netZoo/netZooC" icon="fab fa-github" %}}netZooC{{% /button %}}

### Changes that may affect results

{{% expand "2023: CONDOR community assignments may change with igraph 0.10 (netZooPy 0.9.16)" %}}
netZooPy 0.9.9 to 0.9.15 required python-igraph < 0.10, because newer versions of igraph change the community assignments in CONDOR.
netZooPy 0.9.16 (September 2023) lifted this constraint, as recommended by the igraph developers, so CONDOR results obtained with netZooPy >= 0.9.16 and igraph >= 0.10 may differ from those of earlier versions. See the [netZooPy changelog](https://netzoopy.readthedocs.io/en/latest/changelog.html).

Commits: netZooPy [729ed91](https://github.com/netZoo/netZooPy/commit/729ed912484efdf1b6d419f9d8410e46edb229c4) and [9754317](https://github.com/netZoo/netZooPy/commit/97543178387ee611845e3aff6abc18b773da767d) set the igraph < 0.10 pin in 0.9.9, and [9f8d8bf](https://github.com/netZoo/netZooPy/commit/9f8d8bfe906bf31240a0555f627e1b6848f2093b) removed it in 0.9.16.
{{% /expand %}}

{{% expand "2022: LIONESS bug fixed in netZooPy 0.8.2" %}}
In netZooPy 0.8.1 and earlier, PANDA and PUMA updated their motif prior in place when they ran on the CPU (the default). As a result, LIONESS started each single-sample network from the final PANDA or PUMA network instead of the motif prior.
netZooPy 0.8.2 (February 2022) [fixed this](https://github.com/netZoo/netZooPy/pull/218), and netZooPy LIONESS results are now consistent with netZooR. If you computed LIONESS networks with netZooPy 0.8.1 or earlier, we recommend recomputing them.
PyPI has no netZooPy release between 0.8.1 and 0.10.8 (November 2024), so `pip install netZooPy` installed the affected 0.8.1 until then; `pip show netZooPy` shows which version you have.
The [netZooPy changelog](https://netzoopy.readthedocs.io/en/latest/changelog.html) lists this fix under 0.9.0, which has the same PANDA, PUMA and LIONESS code as 0.8.2.

Commit: netZooPy [81ee8c3](https://github.com/netZoo/netZooPy/commit/81ee8c3d67207bdedb75837235aab05b71a0cb49).
{{% /expand %}}

{{% expand "2020: CONDOR community assignments changed with python-igraph (netZooPy 0.7.2)" %}}
Following the update of python-igraph package from 0.7.1.post6 to newer versions, the assignment of communities in condor as implemented in netZooPy [has changed](https://github.com/netZoo/netZooPy/issues/82).
netZooPy >= 0.7.2 imports newer versions of python-igraph > 0.7.1.post6, therefore the results of condor in netZooPy < 0.7.2 and netZooPy >= 0.7.2 could be different.

Commits: netZooPy [066c0e9](https://github.com/netZoo/netZooPy/commit/066c0e93d0f81fe8ade404b8cd4446eb9dbc41d7) unpinned python-igraph from 0.7.1.post6, and [e27d2c0](https://github.com/netZoo/netZooPy/commit/e27d2c0c76fe42ae9ea3d415a113a8bbde641e6e) updated the CONDOR test results.
{{% /expand %}}

{{% expand "2019–2020: New default data processing in PANDA (netZooR 0.6.1, netZooPy 0.6.1, netZooM 0.4.1)" %}}
Starting from netZooM 0.4.1, netZooPy 0.6.1, and netZooR 0.6.1 (which includes pandaR 1.19.4), the default data processing step in PANDA has changed. Data processing was modified in
all platforms to give the same output as PANDA in netZooC, which adds rows of zeros if a gene/TF is missing in at least one prior (expression, motif, ppi). The previous behavior
can be accessed through the 'legacy' option in the variable mode. The option 'intersection' of the variable mode removes missing TFs/genes if they are absent from at least one
prior.

Commits: netZooM [bf879d9](https://github.com/netZoo/netZooM/commit/bf879d9cdeabd7a7abed062cbd4028637abd8609), netZooPy [5088e73](https://github.com/netZoo/netZooPy/commit/5088e731cb2a27bdc7b0b613fa0ac9d7841d6795), netZooR [2d1555a](https://github.com/netZoo/netZooR/commit/2d1555acff5f5c2add738dfdc630821a204adeb7) (the `panda.py()` and `lioness.py()` wrappers), and pandaR [07036af](https://github.com/jnpaulson/pandaR/commit/07036af4c65ced2814211adcfedf596aa99efd52) (`panda()` in R, pandaR 1.19.4).
{{% /expand %}}

### Live status

Continuous integration (ZooKeeper) runs on GitHub Actions for netZooR, netZooPy, netZooM, and netZooC.

R &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - [build status](https://github.com/netZoo/netZooR/actions) ([Ubuntu](https://github.com/netZoo/netZooR/actions), [macOS](https://github.com/netZoo/netZooR/actions), [Windows](https://github.com/netZoo/netZooR/actions)) - [coverage](https://codecov.io/gh/netZoo/netZooR)

Python &nbsp; - [build status](https://github.com/netZoo/netZooPy/actions) ([Ubuntu](https://github.com/netZoo/netZooPy/actions), [macOS](https://github.com/netZoo/netZooPy/actions)) - [coverage](https://codecov.io/gh/netZoo/netZooPy)

MATLAB - [build status](https://github.com/netZoo/netZooM/actions) ([Ubuntu](https://github.com/netZoo/netZooM/actions)) - [coverage](https://codecov.io/gh/netZoo/netZooM)

C &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - [build status](https://github.com/netZoo/netZooC/actions) ([Ubuntu](https://github.com/netZoo/netZooC/actions), [macOS](https://github.com/netZoo/netZooC/actions)) - [coverage](https://codecov.io/gh/netZoo/netZooC)

{{% notice info %}}
netZoo{R,Py,M,C} is a community maintained package licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).
{{% /notice %}}

### Labs

![labs](https://github.com/netZoo/netZoo.github.io/blob/master/docs/images/labs-01.png?raw=true "Labs")

{{< rawhtml >}}
<!-- Place this tag in your head or just before your close body tag. -->
<script async defer src="https://buttons.github.io/buttons.js"></script>
{{< /rawhtml >}}
