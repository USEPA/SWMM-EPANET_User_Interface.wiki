The SWMM and EPANET user interface applications are built using the same architecture and share many components. This document describes the architecture and the folder structure of the source code repository.

At the top level of the repository, source code is found inside the [src](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src) folder. Inside src:

* [Externals](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals): components needed by this project that are from or related to other projects

  - [Externals/epanet/model](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/epanet/model): the EPANET model for running the simulation

  - [Externals/epanet/outputapi](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/epanet/outputapi): code for reading EPANET model output

  - [Externals/swmm/model](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/swmm/model): the SWMM model for running the simulation

  - [Externals/swmm/outputapi](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/swmm/outputapi): code for reading SWMM output

  - [Externals/swmm/profile_plot](https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/Externals/swmm/profile_plot.py): SWMM profile plotting

  - [Externals/test](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/test): experimental EPANET regression tests

  - [Externals/appdirs](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/Externals/appdirs.py): methods for finding application-specific directories

* [core](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/core): classes for accessing model inputs including reading and writing input files 
  - files directly in this folder are shared between the two models
  - [core/epanet](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/core/epanet): EPANET-specific classes for accessing model inputs 
  - [core/swmm](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/core/swmm): SWMM-specific classes for accessing model inputs

* [icons](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/icons): small images for toolbar buttons

* [plugins](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/plugins): components of the user interface that can be loaded at runtime

* [scripts](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/scripts): examples of how user-created Python scripts can automate tasks

* [ui](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/ui): the main application including all the windows in the user interface
  - files directly in this folder are shared between the two models
  - [ui/EPANET](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/ui/EPANET): EPANET-specific user interface components
  - [ui/SWMM](https://github.com/USEPA/SWMM-EPANET_User_Interface/tree/master/src/ui/SWMM): SWMM-specific user interface components

Either application is launched by creating the model-specific main form: [ui/EPANET/frmMainEPANET](https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/ui/EPANET/frmMainEPANET.py) or [ui/SWMM/frmMainSWMM](https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/ui/SWMM/frmMainSWMM.py). Both of these inherit from [ui/frmMain](https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/ui/frmMain.py)