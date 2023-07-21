**This WIKI summarizes how to set up a working Anaconda development environment as we use it to develop PZero.**


***


**1) Install Anaconda3 as single user from installer:**

Download Anaconda 3 from https://www.anaconda.com/distribution/#download-section and install as single user (system-wide installation is to be avoided since it causes problems with PATH and permissions).

Then from the Anaconda terminal upgrade:

```
conda update conda
conda update anaconda-navigator
conda update anaconda
```

Then test Anaconda Navigator:

```
anaconda-navigator
```

Included in this installation you have a base environment with standard Python tools (check with `conda list`).

Recommended: You can install PyCharm from Anaconda Navigator or downloading from [the JetBrains site](https://www.jetbrains.com/pycharm/). An academic license [can be requested here](https://www.jetbrains.com/shop/eform/students). For PZero we tend to use PyCharm.

Optional: You can install VSCode from Anaconda Navigator or downloading from [the Microsoft site](https://code.visualstudio.com/).

To add a link to the Anaconda Prompt, and Jupyter Notebook and Lab in the Windows right-click context menu, useful to launch them from within any folder, follow the instructions in [conda_shortcuts](https://github.com/andrea-bistacchi/conda_shortcuts).

Instructions for installing conda on Linux can be found in **[this quick guide](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)**. 

_With this you have a fully working Anaconda development environment._


***


**2) How to create the standard PZero environment used in this project:**

If you already have a pzero environment, completely remove it:

```
conda activate base
conda remove --name pzero --all
```

Create a new pzero environment from scratch:

```
conda update -n base -c conda-forge conda
conda create -n pzero python=3.8
conda activate pzero
conda config --env --set channel_priority strict
conda config --env --add channels loop3d
conda config --env --add channels conda-forge 
conda install pyqt qtpy shapely=1.8 geopandas vtk>=9.2 pyvistaqt rasterio vedo xarray cmocean colorcet mplstereonet seaborn laspy ezdxf lxml openpyxl pythreejs pytest sphinx sphinx_rtd_theme pyinstaller loopstructural blackd
```

Alternatively you can create the pzero environment importing a .yml file:

```
conda env create -n pzero -f ./PZero/envs/environment.yml
#or
conda env create -n pzero -f ./PZero/envs/environment.yml
```

The resulting .yml files can been saved into the repository:

```
conda env export --from-history > "./PZero/envs/std-environment.yml"
conda env export > "./PZero/envs/environment.yml"
```

To write or reformat clean Python code for PZero, we use the [BlackConnect plugin](https://plugins.jetbrains.com/plugin/14321-blackconnect) in PyCharm, that can be installed from PyCharm > Settings > Tools > External Tools. After installing, it should be find under Tools > BlackConnect (if the blackd package is installed as in the pzero environment), otherwise check in PyCharm > Settings > Tools > BlackConnect.

_Standard users can stop here._


***


**3) How to manage conda environments:**

If you have an environment.yml file to set up the conda environment, in a conda terminal, navigate to the folder where you have it (e.g. ./pzero/envs) and import the environment with:

```
conda env create -n pzero -f environment.yml  (full environment specification, works for Windows and maybe for other OS's)
#or
conda env create -n pzero -f std-environment.yml  ("from history" environment specification, works for all OS's)
```

Otherwise create the environment with a base configuration with:

```
conda create -n pzero
#or
conda create --name pzero
```

Then you must activate the environment to start using it:

```
conda activate pzero
```

To use a specific version of Python (e.g. 3.6) use:
```
conda create -n <my_env> python=3.6
```

To install a particular package (e.g. scipy 0.15.0) use:

```
conda create -n <my_env> scipy=0.15.0
```

To add additional channels (e.g. the fundamental conda-forge):

```
conda config --add channels conda-forge
```

The pattern to install packages with conda or pip is:

```
conda install scipy=0.15.0
# or
python -m pip install scipy=0.15.0
```

As a general rule, conda packages are "better" than pip packages since they are binaries, and since the package compatibility is checked in a more detailed way. So always try to install from conda, if possible, and in any case install first all the conda packages, and later on the pip packages.

In general, use the python -m pip option to install from pip as suggested e.g. [here](https://snarky.ca/why-you-should-use-python-m-pip/) and [here](https://stackoverflow.com/questions/25749621/whats-the-difference-between-pip-install-and-python-m-pip-install).

To add channels to a specific environment use (from within the environment):

```
conda config --env --add channels <channel name>
```

To list all environments (the active one is evidenced with a *) use:

```
conda env list
```

To update an environment (however deleting a rebuilding from scratch seems more reliable):

```
conda env update --prefix ./env --file environment.yml  --prune
```

To clone an environment:

```
conda create --name <my_clone> --clone <my_env>
```

To export an environment.yml file:

```
conda activate <my_env>  # if not already activated
conda env export > environment.yml
```

Exporting an environment "from history" is more reliable across platforms:

```
conda env export --from-history > environment.yml
```

This will only include packages that you have explicitly asked for, solving for platform-specific dependencies, as opposed to including every package in your environment, avoiding to introduce packages that may not be compatible across platforms.  

To remove an environment and all its packages:
```
conda remove --name <my_env> --all
#or
conda env remove --name <my_env>
```

If you really need to combine conda and pip packages (should be avoided if possible), you must use an isolated conda environment (never do this in the base environment). Only after conda has been used to install as many packages as possible, should pip be used to install any remaining software. If modifications are needed to the environment, it is best to create a new environment from scratch rather than running conda after pip. When appropriate, conda and pip requirements should be stored in text files.
