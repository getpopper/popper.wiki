# Popper for Data Science Papers

The following describes a series of steps to 
bootstrap a data science paper that follows the Popper convention 
using the Popper-CLI tool. Popper in this scenario is followed so that 
datasets are properly referenced and analysis scripts used to process 
data (as well as any output data) are versioned and associated to an
article. For more on the Popper convention, look at the 
[[Intro-to-Popper]] article.

While in this guide we use LATeX, Docker, dpm and Jupyter, any of 
these can be swapped for equivalent tools. To learn more about how to 
use other tools and how the Popper convention is toolchain-agnostic, 
see [here](Intro-to-Popper/#tool-agnosticism).

# Requirements

  * [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  * [docker](https://docs.docker.com/engine/installation/)
  * [popper-cli](https://github.com/systemslab/popper/releases)

# Initialize a Popper Repository

Our Popper-CLI tool assumes a git repository exists. To create one:

```bash
mkdir mypaper
cd mypaper
git init
echo "# My Paper Repo" > README.md
git commit -m "First commit of my paper repo."
```

See 
[here](https://help.github.com/articles/good-resources-for-learning-git-and-github/) 
for a list of good resources for learning git. Once a git repo exists, 
we can invoke the popper-cli tool:

```bash
cd mypaper
popper init
```

The above creates a `.popper.yml` file that contains configuration 
options for the CLI tool. This file has to be included in the git repository.
More information on the configuration options can 
be found [here](). For an explanation on the folder structure of a 
Popper repo, see [here]().

# Adding a New Experiment

The Popper convention outlines how to make it practical to generate 
reproducible experiments. As part of our effort, we maintain a list 
of experiment templates that have been "popperized" (see 
[here](Intro-to-Popper) for an explanation of what constitutes a 
Popper-compliant experiment). To see a list of available experiments:

```bash
popper experiment list
```

In order to add a new experiment, we refer to a template and assign a 
name to it. The general invocation form is the following:


```bash
popper experiment add <template> <experiment-name>
```

For example, assume we want to analyze data from an experiment in the 
area of meteorological sciences (a template created as part of the 
[Big Weather Web project](http://bigweatherweb.org)):

```bash
popper experiment jupyter-bww myexperiment
```

This data analysis experiment consists of one dataset and a jupyter 
notebook ... . To visualize this experimet:

```bash
cd experimetns/myexperiment
./visualize
```

The above opens a browser and points it to the notebook. In this
example, a dataset exists in the `experiments/myexperiment/datasets`
folder.

For this experiment we assume that input data has been externally 
generated, i.e. dataset creation is not part of the project. Also, the 
analysis runs on a single machine.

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

# Generating Image Files

In Jupyter, one says:

```python
fig.save('foo.png')
```

The `datasets` folder is available in the filesystem that jupyter has 
available to it.

# Documenting the Experiment

After we're done with our experiment, we might want to document it and 
add a paper. We'll use the generic `article` latex template (more 
templates available 
[here](https://github.com/systemslab/popper-templates) or by doing 
`popper paper list`):

```bash
popper paper add latex-ams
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
