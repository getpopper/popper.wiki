While being Popper-compliant doesn't require projects to structure the 
content of an experiment in any particular way, organizing files in 
the way it is described here allows experiment implementations to take 
advantage of the service that we host at `popperci.falsifiable.us`.

# Experiment Folder Structure

An example minimal experiment folder structure is shown below:

```bash
$> tree -a paper-repo/experiments/myexp
paper-repo/experiments/myexp/
├── README.md
├── run.sh
└── validate.sh
```

Every experiment has a `run.sh` and `validate.sh` scripts. Both return 
non-zero exit codes if there's a failure. `validate.sh` prints to 
standard output one line per validation, denoting whether a validation 
passed or not. For example:

```
[true] Check that algorithm A outperforms B
[false] Check that network throughput is 2x the IO bandwidth
```

In general, the form for validation results is `[true|false] 
<statement>`.

# Subfolders

Folders named `docker`, `ansible`, `datapackages` or `vagrant` have 
special meaning. For each of these, tests are executed that check the 
integrity of the associated files (see next subsection). For example:

```bash
$> tree -a paper-repo/experiments/myexp
paper-repo/experiments/myexp/
├── README.md
├── ansible
│   ├── ansible.cfg
│   ├── machines
│   ├── playbook.yml
│   └── vars.yml
├── run.sh
└── validate.sh
```

The above experiment folder is orchestrated via ansible and the 
associated files are stored in an `ansible` folder. When checking the 
integrity of this experiment (see next subsection), this folder is 
inspected and associated files are checked to see if they're healthy. 
The following is a list of currently supported folder names and their 
CI semantics:

  * `docker`. An image is created for every folder containing a 
    `Dockerfile`.
  * `ansible`. The syntax of the `.yml` files is checked.

Support for others is in the making.

# CI Integration

The `popper ci create` subcommand generates a file that is placed at 
the root of the project, e.g. a 
[`.travis.yml`](https://docs.travis-ci.com/user/customizing-the-build) 
or [`Jenkinsfile`](https://jenkins.io/doc/book/pipeline/jenkinsfile/). 
While this can potentially work for multiple CI systems, we currently 
only support [TravisCI](https://travis-ci.org).

In general, the goal for a CI system is to go over the following 
steps:

 1. Ensure that every dependency is healthy. For example, ensure that 
    external repos can be cloned correctly or that datasets are 
    referenceable.
 2. Check the integrity of every special subfolder (see previous) 
    section.
 3. Trigger an execution on one of the supported backends.

# `.popper.yml` file syntax

As part of `popper ci create`, a `.popper.yml` file is added to the 
root of the project. This file is used to specify the backend used for 
executing the `run.sh` and `validate.sh` scripts. For projects that 
enable CI, the `run.sh` script should assume there is a `machines` 
file that is written with the available hostnames or IPs assigned by 
the backend.

## CloudLab

Specifying an account name:

```yaml
cloudlab:
  project: schedock
  username: ivotron
  profile: My Cloudlab Profile
  cluster: clemson
```

Possible values for `cluster` are `clemson`, `utah`, `wisconsin`, 
`emulab`, `apt-utah` and `utahddc`.

# Popper Dashboard

We have a service at `popperci.falsifiable.us` that shows the status 
of the experiments in a project. For each project, this is a table 
with the follow columns:

```
| experiment | revision | status | time | date |
```

There are three possible statuses for every experiment: `FAIL`, `PASS` 
and `GOLD`. Clicking on an entry shows a sublist with the following 
columns:

```
| validations | status |
```

There are two possible values for `status`, `FAIL` or `PASS`. When the 
experiment status is `FAIL`, this list is empty. When the experiment 
status is `GOLD`, the status of all validations is `PASS`. When the 
experiment runs correctly but one or more validations fail 
(experiment's status is `PASS`), the status of one or more validations 
is `FAIL`.

## Assumptions on experiments

  * only bash, git and docker are currently available.
  * repos and submodules are public and using `https` URLs.
  * scripts don't use `sudo`.
  * cannot use `-t` or `-i` when invoking `docker run`.
  * ssh key is available via an ssh agent (`SSH_AUTH_SOCK` variable 
    pointing to socket file).
  * other secrets are available via environment variables