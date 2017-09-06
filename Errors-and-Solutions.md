# Troubleshooting

Surfacing problems and their possible solutions.

## GeoPandas install through conda-forge messes up fiona

Encountered as 
``` python
    from fiona import compat
ImportError: cannot import name 'compat'
```

or 
``` python
    from fiona.ogrext import Iterator, ItemsIterator, KeysIterator
ImportError: DLL load failed: The specified module could not be found.
```
or
``` python
    from fiona.ogrext import Iterator, ItemsIterator, KeysIterator
ImportError: libicui18n.so.56: cannot open shared object file: No such file or directory
```

Create a clean, new conda env for rivus. This can resolve multiple channel issues.

If that did not help install geopandas with pip (and do not install fiona with conda).
(See the envirnment.yml in repo-root)

## Arguments Exception from fiona

See [example](https://github.com/tum-ens/rivus/commit/04d2a493ba99f2581c43d0db7663a42e88209b03)

Encountered as:
``` python
  File "fiona/ogrext.pyx", line 394, in fiona.ogrext.Session.start (fiona/ogrext2.c:8430)
  File "fiona/_err.pyx", line 183, in fiona._err.GDALErrCtxManager.__exit__ (fiona/_err.c:1809)
  File "fiona/_err.pyx", line 58, in fiona._err.CPLE_BaseError.__init__ (fiona/_err.c:1242)
TypeError: __init__() takes exactly 4 positional arguments (2 given)
```
Solution: check the contents of your shapefile.cpg!
It is highly probable that it should state "UTF-8" correctly and nothing else.