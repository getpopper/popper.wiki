# Popper for Data Science Papers

The following describes in detail the series of steps required to 
"popperize" a data science project. We assume:

  * Input data has been externally generated, i.e. dataset creation is 
    not part of the project.
  * Analysis runs on a single machine.

Popper in this scenario is followed so that datasets are properly 
referenced and analysis scripts used to process data (as well as any 
output data) are versioned and associated to the manuscript.

In this article we use LATeX, Docker, Datapackage and Jupyter, but any 
of these can be swapped for equivalent tools. To learn more about how 
to use other tools and how the Popper convention is 
toolchain-agnostic, see [here]().

# Requirements

  * [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  * [docker](https://docs.docker.com/engine/installation/)
  * [popper-cli](https://github.com/srl/popper/releases)

# Initialize a Popper Repository

```bash
mkdir mypaper
cd mypaper
popper init
```

For more info on the folder structure of a Popper repo, see [here](). 
This initializes a git repo if it doesn't exist.

# Adding a New Experiment

To add an experiment:

```bash
popper experiment add jupyter-scipy myexperiment
```

The jupyter-scipy template has... . More templates can be shown by 
doing:

```bash
popper experiment list
```

In this example, a dataset exist in the 
`experiments/myexperiment/datasets` folder:

# Adding More Datasets

Datasets are stored (or referenced) in the `datasets/` folder of each 
experiment, with one subfolder for each dataset. For examples see 
here.

To add or reference a new dataset:

```bash
popper dataset add myexperiment http://motherlode.ucar.edu:8080/thredds/bww/
```

By default, Popper uses follows the `datapackage` specification and 
tools. Other domain-specific ones are available in

# Generating Image files

In Jupyter, one says:

```python
fig.save('foo.png')
```

The `datasets` folder is available in the filesystem that jupyter has 
available to it.

# Documenting the Experiment

After we're done with our experiment, we might want to document it and 
add a paper. We'll use the generic `article` latex template (more 
templates available [here]() or by doing `popper paper 
list-templates`):

```bash
popper paper init latex
```

Let's assume we will have a new section in the LATeX file called _My 
Experiment_ where we describe our experiment. We will make use of the 
figure that we generated in the previous section. We can make the 
assumption that the experiments folder is available at the level of 
the latex file, for example:

```tex
[figure](experiments/myexperiment/figures/foo.png)
```

To generate a PDF:

```bash
cd paper
./build
```
