## New python files

Start new files with encoding declaration:

    # -*- coding: utf-8 -*-

Specify imports in the following order: system, `blank line`, 3rd-party, `blank line`, own; all sorted alphabetically:

    import os
    import platform
    import sys

    from matplotlib import peplos as pat
    from tqdm import tqdm

    from spectrochempy.core.nddataset.dataset import NDDataset
    from spectrochempy.core.analysis.svd import SVD
    from spectrochempy.core.dataset.ndcoord import Coord

Write unit tests, if possible

## PEP-8 coding style

In general, we try to follow the PEP8 style guide (https://www.python.org/dev/peps/pep-0008/). 

This can be checked directly in PyCharm with code inspection tools.

Alternatively one can use the `flake8` package (https://flake8.pycqa.org/en/latest/), running in the terminal and from the root directory of SpectroChemPy: 

``` shell
$ conda install flake8 -y
$ flake8
``` 
or 
```
$ flake8 path/to/code/to/check
```

However we have some deviation with respect to these strict  rules, and one of the most important is the line width that is been set in SpectroChemPy to `120 characters` (Right margin setting in PyCharm) instead of 72 in the PEP8 convention. 

Also sometimes it is necessary to bypass some rules, such the one requiring all imports made at the top of each modules. To bypass this convention, sometimes we use the following : `# noqa E402` on the line affected.

The configuration settings for flake8 are in `setup.cfg`.

