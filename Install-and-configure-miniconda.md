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



Install git
---------------

|git| `Git <https://git-scm.com>`_ is a free and open source distributed control system used in well-known software
repositories, such as `GitHub <https://github.com>`_ or `Bitbucket <https://bitbucket.org>`_.  For this project, we use
a `GitHub <https://github.com>`_ repository.

Depending on your operating system you may refer to these pages for installation instructions:

* `Download Git for macOS <https://git-scm.com/download/mac>`_ (One trivial option is to install
  `XCode <https://developer.apple.com/xcode/>`_ which is shipped with the git system).

* `Download Git for Windows <https://git-scm.com/download/win>`_.

* `Download for Linux and Unix <https://git-scm.com/download/linux>`_. For the common Debian/Ubuntu distribution,
  it is as simple as typing in the Terminal:

  .. sourcecode:: bash

        sudo apt-get install git

* Alternatively, once miniconda or anaconda is installed, one can use conda to install git:

  .. sourcecode:: bash

        conda install git

To check whether or not *git* is correctly installed, use:

.. sourcecode:: bash

    git --version

Optional: install a GUI git client
------------------------------------

Once your installation of **git** is complete, it may be useful (and we recommend it) to install a GUI client for the git
version system.

We use the `SourceTree client <https://www.sourcetreeapp.com>`_
(which can be installed on both Windows and Mac operating systems).
To configure and learn how to use the sourcetree GUI application, you can consult
this `tutorial <https://confluence.atlassian.com/bitbucket/tutorial-learn-bitbucket-with-sourcetree-760120235.html>`_

However, any other GUI can be interesting, or if you prefer, it is possible to use only the command line in a terminal.

Note that an IDE such as PyCharm (see ...) have an integrated GUI git client which can be used in place of an external application.