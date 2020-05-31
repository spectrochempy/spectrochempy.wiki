By default NDDataset with wavenumbers (infrared) or ppm units (NMR) are plotted with coords in descending order. This can be prevented by passing `reverse=False`:

``` python
X.plot(reverse=False)
```

Conversely, other plots use by default the ascending order, but this can also be changed:

``` python
X.plot(reverse=True)
```
-----
[[Home]]