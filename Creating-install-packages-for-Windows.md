Using pyinstaller (pip install pyinstaller)

Edit pyinstaller file in Python installation folder (for example Anaconda2 or OSGeo4W64/apps/Python27) in /Lib/site-packages/PyInstaller/loader/rthooks/pyi_rth_qt4plugins.py:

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

The source code needs to be checked out of GitHub. These instructions assume it is checked out into ~\SWMM-EPANET_User_Interface, a folder that contains, among other things, a folder named src. In place of the tilde, use the full path while following these instructions.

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
