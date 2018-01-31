The ``1d_pimc`` executable will print on file the outputs in the working directory specified when the program was run. Three output files are produced, each one with an header in the first line (starting with #) in which all the information given in the ``init`` file are printed so that to avoid losing information about the run that generated the data. For example, the header corresponding to the ``init`` file in the [Readme.md][1] would be
```
# 4 100 0.1 1 100 harmonic 2 3.0 0. nointeraction 1 0.0 5000 10 0
data
data
data
...
```

[1]: https://github.com/ndrearu/1d_pimc/blob/master/README.md