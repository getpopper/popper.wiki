A very common workflow for experiments with a computational component 
is the following:

![Experimentation Workflow. The analogy of a lab notebook in 
experimental sciences is to document an experiment's evolution. This 
is rarely done and, if done, usually in an ad-hoc way (an actual 
notebook or a text file).](figures/workflow.png)

Although there are some projects or papers that don't fit this 
description we focus on this one since it covers a large portion of 
experiments out there. The implementation and documentation of an 
experiment, is commonly done in a ad-hoc way (custom bash scripts, 
storing in local archives, etc.).

The idea behind Popper is simple: make an article self-contained by 
including in a code repository the manuscript along with every 
experiment's code, orchestration, inputs, validation, parametrization 
and results. To this end we propose leveraging state-of-the-art 
technologies and applying a DevOps approach to the "implementation" of 
an article.

![DevOps approach to Experiments.](figures/workflow_devops.png)

Popper is a convention (methodology) to map the components of an 
experiment and article to the engineering best-practices that are 
commonly applied in open-source software projects. There are two main 
goals for this convention:

 1. It should be usable in as many research projects as possible, 
    regardless of their domain.
 2. It should abstract the underlying technologies.

If, from an article's inception, researchers make use of the DevOps 
toolbox (make use of version-control systems, lightweight OS-level 
virtualization, automated multi-node orchestration, continuous 
integration and web-based data visualization), then re-executing and 
validating an experiment becomes practical.

# Popper-compliant Experiments

We say that an experiment is Popper-compliant if it its code, 
orchestration, dependencies, results, parametrization and validation 
self-contained. By self-contained, we mean available in a code 
repository with dependencies available in artifact and data 
repositories. If resources are available, we can execute the a 
Popper-compliant (or "popperized") experiment can be executed in its 
entirety. Additionally, the commit log becomes the lab notebook, which 
makes the history of changes made to it available to readers, an 
invaluable tool to learn from others and "stand on the shoulder of 
giants". A "popperized" experiment also makes it easier to advance the 
state-of-the-art, since it becomes easier to extend existing work by 
applying the same model of development in OSS (fork, make changes, 
publish new findings).

A list of popperized experiments is available in the [Popper 
Templates](https://github.com/systemslab/popper-templates) repository. 
See [below](#popper-templates-and-the-popper-cli-tool) for how to use 
the Popper-CLI tool to easily explore the templates repository and add 
experiments to a paper repository.

# Popper-compliant Tools

While Popper applies to a wide variety of toolchains, it is not 
universal. We generally require tools to have two basic properties:

 1. Referenceable assets. Ability to associate IDs to assets (code, 
    binaries, configuration and data).
 2. Scriptability. The tool in question has to be amenable to 
    automation (scriptable). In general, given a high-level, 
    human-readable script (or asset ID), the tool should be able to 
    act upon it.

Examples of non-popperizable tools:

  * MS Word: to the best of our knowledge, it is not possible to have 
    a document and invoke Word so that it updates the document with 
    newer version of figures or tables (in the same way that, e.g. 
    LATeX can).
  * Virtualbox: While it is possible to automate operations, doing so 
    its cumbersome. A more general solution is Vagrant, which makes 
    automating VMs much easier.
  * Google Spreadsheets: Google provides an API and allows the 
    automation of spreadsheets using this API. Compare this against 
    the scriptability of Jupyter Notebooks.

The notion of Popper-compliance closely resembles the high-level 
guidelines of the [Twelve-Factor App](http://12factor.net/), 
re-purposed for an academic setting, i.e. we aim for the 
_Twelve-factor Experiment_.
