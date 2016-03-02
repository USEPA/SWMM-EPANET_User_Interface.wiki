# Using PyInstaller to make a package for SWMM or EPANET

pip install pyinstaller

Edit a file to make PyInstaller set the correct api version: In the Python installation folder (for example Anaconda2 or OSGeo4W64/apps/Python27) in Lib/site-packages/PyInstaller/loader/rthooks, edit the file pyi_rth_qt4plugins.py.

After the lines:

    import os
    import sys

Insert the following lines:

    os.environ['QT_API'] = 'pyqt'
    import sip
    sip.setapi("QString", 2)
    sip.setapi("QVariant", 2)

Edit the QT Console file Lib/site-packages/qtconsole/qt_loaders.py to insert "return True" at the top of the function has_binding. (Otherwise the checking it does will fail in the pyinstaller package and the program will not run.)

The source code needs to be checked out of GitHub. These instructions assume it is checked out into ~\SWMM-EPANET_User_Interface, a folder that contains, among other things, a folder named src. In place of the tilde at the beginning, use the full path while following these instructions.

In a command prompt, first be sure the full path to the src folder is first in PYTHONPATH environment variable, followed by where Python is installed, for example:

    set PYTHONPATH=~\SWMM-EPANET_User_Interface\src;C:\....\Anaconda2

Next, change into the directory containing the model-specific main form, remove any previously created package, and run pyinstaller. For SWMM:

    cd SWMM-EPANET_User_Interface\src\ui\SWMM
    rmdir /S /Q build dist
    pyinstaller frmMainSWMM.spec

For EPANET, these steps are similar:

    cd SWMM-EPANET_User_Interface\src\ui\EPANET
    rmdir /S /Q build dist
    pyinstaller frmMainEPANET.spec

Rename the main executable if desired, for example from frmMainSWMM.exe to SWMM-UI.exe.

Remove any unnecessary libraries included by PyInstaller. In the next release we expect to need some of these, but for now we were able to remove matplotlib, numpy, pandas, scipy, hdf5, alabaster, docutils, mpl-data, and sphynx from the package, shrinking it from 430 to 100 megabytes.

