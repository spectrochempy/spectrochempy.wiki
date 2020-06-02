Todo


## PEP 8 - Style Guide for Python Code

We try to follow the PEP8 style guide (https://www.python.org/dev/peps/pep-0008/). 

This can be checked directly in PyCharm with code inspection tools, but also and may be more quickly using the 
`flake8` package (https://flake8.pycqa.org/en/latest/), running in the terminal and from the root directory of SpectroChemPy: 

``` shell
$ conda install flake8 -y
$ flake8
``` 
or 
```
$ flake8 path/to/code/to/check
```

However we have some deviation with respect to these strict  rules, and one of the most important is the line width that is been set in SpectroChemPy to `120 characters` instead of 72 in the PEP8 convention. 

Also sometimes it is necessary to bypass some rules, such the one requiring all imports made at the top of each modules. To bypass this convention, sometimes we use the following : `# noqa E402` on the line affected.

The configuration settings for flake8 are in `setup.cfg`.

