# Installation and configuration of Miniconda

## Why Miniconda? 

If you haven't already done so, install [Miniconda] (https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html).

Although [Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html) is certainly one of the best choices for installing python and the many packages needed for scientific development, I think it has a big disadvantage for developers: the installed packages are so numerous that it becomes difficult to know which ones are really necessary for the project.

That's why we'll rather turn to [Miniconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html), in order to better control and detect possible incompatibilities.

## To install Miniconda :

* Go to the Miniconda download page (https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html).
* Choose your platform and download one of the available installers, *for example *, version 3.7 or +.
* Install the version you just downloaded, following the instructions on the download page.
  For more information, see [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/download.html#choosing-a-version-of-anaconda-or-miniconda).

## Configure conda

To work on the SpectroChemPy, packages from different conda channel repositories must be installed. To simplify the task, we advise you to install to configure conda only once at first to avoid having to specify the channels each time : 

    conda config --set always_yes yes --set changeps1 no
    conda update -n base conda
    conda config --add channels conda-forge
    conda config --add channels cantera
    conda config --add channels spectrocat
    conda config --set channel_priority flexible

You can find the resulting configuration yaml file in you home directory: `$HOME/.condarc`. 
