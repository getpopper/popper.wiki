This article gives a high-level description on how to get started with 
The Popper Convention. It first describes the general workflow of 
working with a Popper repository and later describes how to fork the 
repository to bootstrap a paper repository.

# General Workflow

_Popper_ is a convention for organizing an article's artifacts 
following the OSS development model that allows researchers to make 
all the associated artifacts publicly available with the goal of 
easing the re-execution of experiments and validation of results. 
There are two main goals for this convention:

 1. It should apply to as many research projects as possible, 
    regardless of their domain. While the use case shown in _Section 
    IV_ pertains to the area of distributed storage systems, our goal 
    is to embody any project with a computational component in it.
 2. It should be applicable, regardless of the underlying 
    technologies. In general, Popper relies on software-engineering 
    practices like continuous integration (CI) which are implemented 
    in multiple existing tools. Applying this convention should work, 
    for example, regardless of what CI tool is being used.

We'll use GitHub, Docker, Binder, CloudLab, Travis CI and Aver as the 
tools/services for every component described in the previous section. 
As stated in goal 2, any of these should be swappable for other tools, 
for example: VMs instead of Docker; Puppet instead of Ansible; Jenkins 
instead of Travis CI; and so on and so forth. Our approach can be 
summarized as follows:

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

For more details on each of this, refer to the [[Popper Workflow]] 
article.

# Paper Repository Bootstraping

To make a paper reproducible:

  1. Fork [the project](/ivotron/popper)
  2. Pick a template (branch) suitable to your needs.
  3. Modify the manuscript and the experiments accordingly.
  4. Submit your article and let the reviewers know that its easily 
     reproducible :smiley:

For example, the 
[`markdown-docker-ansible-jupyter`](/ivotron/popper/tree/markdown-docker-ansible-jupyter) 
branch contains the following structure:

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
  paper.md
  citations.bib
  build.sh
  figures/
    an-experiment-result.png
README.md
```

The `experiments` folder is instantiated with a sample experiment 
implemented in Ansible that makes use of Docker to obtain the binary 
dependencies. The results are stored in a `.csv` file and 
analyzed/graphed using Jupyter (`visualize.ipynb` file). At the end of 
the execution of the experiment, the figure is regenerated. The 
article is written in markdown and, using pandoc, it is converted to 
PDF when the `paper/build.sh` script is invoked.
