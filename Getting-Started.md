_Popper_ is a convention for organizing an article's artifacts 
following a DevOps approach (a.k.a. modern OSS development model). For 
more on the rationale behind this, check the [[Intro to Popper]] 
article. The general repository structure is simple: a `paper` and an 
`experiments` folder on the root of the project with one subfolder per 
experiment. Both, article and experiments, if Popper-compliant, can be 
automatically generated and executed, respectively. For an example of 
what a Popper repo looks like, we show one that makes use of Docker, 
Ansible, and Jupyter for an experiment, and Markdown for the 
manuscript:

```bash
$> tree paper-repo/
README.md
experiments/
  an-experiment/
    README.md
    ansible.cfg
    main.yml
    notebook.ipynb
    parameters
    results.csv
    roles/
      baseliner
      monitoring
    run.sh
    visualize.sh
paper/
  build.sh
  citations.bib
  figures/
    an-experiment-result.png
  paper.md
```

The `experiments` folder contains an experiment implemented in Ansible 
that makes use of Docker to obtain the binary dependencies. The 
results are stored in a `.csv` file and analyzed/graphed using Jupyter 
(`notebook.ipynb` file). The experiment parameters (to Ansible) are 
provided in the `parameters` file. The `run.sh` script executes the 
experiment (invokes Ansible) while the `visualize.sh` script instantiates 
a Jupyter server and opens a browser to interact with the notebook in 
real-time. At the end of the execution of the experiment, the figure 
(`an-experiment-result.png`) is regenerated. The article is written in 
Markdown and, using pandoc (in a docker container), it is converted to 
PDF when the `paper/build.sh` script is invoked.

Popper can be applied to other toolchains, not just the ones used in 
this example. A list of "popperized" experiment and manuscript 
templates is available in the [Popper 
Templates](https://github.com/systemslab/popper-templates) repository. 
The sample experiment shown above can be found [here](). The 
[Popper-CLI](https://github.com/systemslab/popper/tree/master/popper) 
tool makes it easy to retrieve templates and add them to a paper 
repository.

# Guides and Examples

The following is a list of guides on how to "popperize" papers in some 
specific domains:

  * [Starting from scratch](Popper-From-Scratch)
  * [Data Science](Popper-Data-Science)
  * [High Performance Computing (HPC)](Popper-HPC)

<!--
  * [Distributed Systems](Popper-Distributed-Systems)
  * [Games and Playable Media](Popper-Gaming)
 -->

A list of "popperized" papers (submitted for publication) can be found 
[here](Popper-Examples)