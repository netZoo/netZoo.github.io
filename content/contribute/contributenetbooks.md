---
title: "How to contribute to Netbooks"
date: 2019-07-02T08:50:52-04:00
draft: false
---

## Contribution guide

[netbooks](https://netbooks.networkmedicine.org) is a Jupyter notebook tutorial server that hosts several use cases of the Network Zoo tools.


## Preparing the contribution

Please prepare your tutorial as a Python/R [Jupyter notebook](https://jupyter.org/).

Make sure to:

- Avoid saving files on disk

- Avoid making system calls to create folders or call  other programs such as `os.system( someBashCommand )`

- Include substantial documentation of the code and illustrate the use cases with biological/theoretical motivation in the introduction and main takeaway in the conclusion

- Always include the package loading call in the beginning of each tutorial and the references at the end

- Avoid setting working directories using `setwd()/os.chdir()` and instead refer to files by their relative paths

## Minimum standards

Each new contribution should include:

- An introduction that describes the problem at a higher level

- Description of input data files and providing links to their original sources

- Description of the results and how to interpret them.


## Submit the contribution

Please open a new pull request at the [netbooks GitHub repo](https://github.com/netZoo/netbooks) and push the `.ipynb` file.

Once the pull request is merged and deployed to the server, the tutorial will appear for each user the next time their notebook server starts.
