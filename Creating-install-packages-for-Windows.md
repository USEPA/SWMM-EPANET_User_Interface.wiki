# Using PyInstaller to make a package for SWMM or EPANET

pip install pyinstaller

Edit a file to make PyInstaller set the correct api version: In the Python installation folder (for example OSGeo4W64\apps\Python27) in Lib\site-packages\PyInstaller\loader\rthooks, edit the file pyi_rth_qt4plugins.py.

After the lines:

    import os
    import sys

Insert the following lines:

    os.environ['QT_API'] = 'pyqt'
    import sip
    sip.setapi("QString", 2)
    sip.setapi("QVariant", 2)
    sip.setapi("QDate", 2)
    sip.setapi("QDateTime", 2)
    sip.setapi("QTextStream", 2)
    sip.setapi("QTime", 2)
    sip.setapi("QUrl", 2)

Edit the end of this file to comment out trying PySide, then import from PyQt4 differently:

    #try:
    #    from PySide.QtCore import QCoreApplication
    #except ImportError:

    from PyQt4.QtGui import QApplication

    # We set "qt4_plugins" as only one path for Qt4 plugins
    QApplication.setLibraryPaths([os.path.abspath(d)])

Edit the QT Console file Lib\site-packages\qtconsole\qt_loaders.py to insert "return True" at the top of the function has_binding. (Otherwise the checking it does will fail in the pyinstaller package and the program will not run.)

The source code needs to be checked out of GitHub. These instructions assume it is checked out into ~\SWMM-EPANET_User_Interface, a folder that contains, among other things, a folder named src. In place of the tilde at the beginning, use the full path while following these instructions.

Edit the pyinstaller specification file ~\SWMM-EPANET_User_Interface\src\ui\SWMM\frmMainSWMM.spec (or EPANET\frmMainEPANET.spec) to change pathex to match where Lib\site-packages and ~\SWMM-EPANET_User_Interface\ are on your computer.

In a command prompt, first be sure the full path to the src folder is first in PYTHONPATH environment variable, followed by where Python is installed, for example:

    set PYTHONPATH=~\SWMM-EPANET_User_Interface\src;C:\OSGeo4W64\apps\qgis\python;C:\OSGeo4W64\apps\qgis\python\plugins;C:\OSGeo4W64\apps\Python27\DLLs;C:\OSGeo4W64\apps\Python27;C:\OSGeo4W64\apps\Python27\lib;C:\OSGeo4W64\apps\Python27\lib\site-packages

Next, change into the directory containing the model-specific main form, remove any previously created package, and run pyinstaller. For SWMM:

    cd SWMM-EPANET_User_Interface\src\ui\SWMM
    rmdir /S /Q build dist
    pyinstaller frmMainSWMM.spec

For EPANET, these steps are similar:

    cd SWMM-EPANET_User_Interface\src\ui\EPANET
    rmdir /S /Q build dist
    pyinstaller frmMainEPANET.spec

At this point, the dist\frmMain* folder contains all that is needed to run the software, with the main executable named after the main form.

Optional: Remove any unnecessary libraries included by PyInstaller. For MTP 1 we were able to remove matplotlib, numpy, pandas, scipy, hdf5, alabaster, docutils, mpl-data, and sphynx from the package, shrinking it from 430 to 100 megabytes. 

The dist\frmMain* folder can be zipped up into an archive and sent to anyone running 64-bit Windows 7 or newer and they can unzip and run it. 

For MTP 1, the additional step was taken of building an Inno Setup install package from this folder to make installation look more professional than just sending around a zip archive. Inno Setup is a free installer for Windows and is available at: 

http://www.jrsoftware.org/isinfo.php

The Inno Setup configuration file for building each package is included in the repository:

https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/ui/SWMM/SWMM-UI.iss

https://github.com/USEPA/SWMM-EPANET_User_Interface/blob/master/src/ui/EPANET/EPANET-UI.iss