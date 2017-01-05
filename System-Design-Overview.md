The SWMM and EPANET user interface applications are built using the same architecture and share many components. This document describes the architecture and relates it to the folder structure of the source code repository.

At the top level of the repository, source code is found inside the **src** folder. Inside src:

* Externals: components needed by this project that may be from other projects

- Externals\epanet: the EPANET model itself and code for reading EPANET output

- Externals\swmm: the SWMM model itself, code for reading SWMM output, and profile plotting

- Externals\test: experimental EPANET regression tests

- Externals\appdirs: library for finding application-specific directories

* core: classes for accessing model inputs including reading and writing input files 

* icons: small images for toolbar buttons

* plugins: components of the user interface that can be loaded at runtime

* scripts: examples of how user-created Python scripts can automate tasks

* ui: the main application including all the windows in the user interface