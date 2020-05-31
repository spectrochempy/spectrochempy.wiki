The index of a wavelength (or any other type of coord) can be obtained by the '''loc2index()''' method which will return the index corresponding to the closest value:

``` python

>>> X.x.loc2index(2000.0) 
2074
```

The exact value of the coordinate can the be obtained by:  

``` python

>>> X.x[2074].data[0]
1999.53
```
