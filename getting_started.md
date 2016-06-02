# Getting Started

This article gives a high-level description on how to get started with 
The Popper Convention. It first describes the general workflow of 
working with a Popper repository and later describes how to make use 
of the `popper` command to initialize a paper repository.

# General Workflow

Popper is a convention for articles that are developed as an OSS 
project. In the remaining of this paper we use GitHub, Docker, Binder, 
CloudLab, Travis CI and Aver as the tools/services for every component 
described in the previous section. As stated in goal 2, any of these 
should be swappable for other tools, for example: VMs instead of 
Docker; Puppet instead of Ansible; Jenkins instead of Travis CI; and 
so on and so forth. Our approach can be summarized as follows:

  * Github repository stores all details for the paper. It stores the 
    metadata necessary to build the paper and re-run experiments.
  * Docker images capture the experimental environment, packages and 
    tunables.
  * Ansible playbook deploy and execute the experiments.
  * Travis tests the integrity of all experiments.
  * Jupyter notebooks analyze and visualize experimental data produced 
    by the authors.
  * Every image in an article has a link in its caption that takes the 
    reader to a Jupyter notebook that visualizes the experimental 
    results.
  * Every experiment involving performance metrics can be launched in 
    CloudLab, Chameleon or PRObE.
  * The reproducibility of every experiment can be checked by running 
    assertions of the aver language on top of the newly obtained 
    results.

For more details on each of this, refer to the [Popper Workflow] 
article.

# Paper Repository Scaffolding

The `popper init` CLI tool allows to create initialize a new paper 
repository. After executing it, the following folder structure is 
created:

```
experiments/
  an-experiment/
    ansible.cfg
    main.yml
    results.csv
    roles/
      baseliner
      monitoring
    run.sh
    visualize.ipynb
paper/
  paper.tex
  paper.bib
  build
  figures/
    an-experiment-result.png
README.md
```

The `experiments` folder is instantiated with a sample experiment 
implemented in Ansible. For more on how to modify the behavior of the 
scaffolding, execute `popper help init`.
