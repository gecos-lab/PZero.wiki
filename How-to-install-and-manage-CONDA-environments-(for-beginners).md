**This WIKI summarizes how to set up a working Anaconda development environment as we use it to develop PZero.**


***


**1) Install Anaconda3 as single user from installer:**

Download Anaconda or Conda from https://www.anaconda.com/download or https://docs.conda.io/projects/conda/en/latest/index.html and install as single user (system-wide installation is to be avoided since it causes problems with PATH and permissions).

In case of any problem with a previous Anaconda installation, you can clean it following [these notes](https://github.com/gecos-lab/PZero/wiki/How-to-completely-clean-your-CONDA-installation-(for-beginners)).

Then from the Anaconda terminal upgrade all:

```
conda update conda
conda update anaconda-navigator
conda update anaconda
```

Then test Anaconda Navigator:

```
anaconda-navigator
```

Included in this installation you have a `base` environment with standard Python tools (check with `conda list`).

To add a link to the Anaconda Prompt, and Jupyter Notebook and Lab in the Windows right-click context menu, useful to launch them from within any folder, follow the instructions in [conda_shortcuts](https://github.com/andrea-bistacchi/conda_shortcuts).

Instructions for installing conda on Linux can be found in **[this quick guide](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)**. 

_With this you have a fully working Anaconda development environment._


***


**2) How to install the standard PZero environment used in this project:**

If you already have a pzero environment, completely remove it:

```
conda activate base
conda remove --name pzero --all
```

Then install a new pzero environment from a YML file in the ./Pzero/envs/ folder:

```
conda env create -n pzero -f ./PZero/envs/environment.yml

#or

conda env create -n pzero -f ./PZero/envs/environment-from-hystory.yml
```

_Standard users and developers can stop here._

To manage conda environments, refer to the notes in the ./PZero/envs/ that are regularly updated.


