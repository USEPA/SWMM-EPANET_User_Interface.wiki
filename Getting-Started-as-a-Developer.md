# Install software to access GitHub #
There are several options available, some with command-line access and others with Explorer shell integration or stand-alone GUIs. The PyCharm development environment, which we recommend, can access git if it is installed from:  
https://git-scm.com/downloads

# Install PyCharm Community IDE #
https://www.jetbrains.com/pycharm/
This is the recommended development environment, but you can use your favorite Python development environment.

# Get source code from GitHub
## Using PyCharm:
Start PyCharm, click “Check out from Version Control”, choose GitHub.  
Log in and choose whether to save your password or use a master password.  
Repository URL: https://github.com/USEPA/SWMM-EPANET_User_Interface.git  
Directory: choose the parent directory to put the new directory in.  
Directory Name: recommend leaving it as the default: SWMM-EPANET_User_Interface  
Press Clone.
Answer Yes when asked whether to open the directory.  
If you do not see the project files, use View/Tool Windows/Project.  
This is the latest release version. For the development version, find “Git: master” in the status bar in the lower right part of PyCharm, click it, choose another branch such as origin/dev or origin/dev-ui, “Checkout as new local branch”,
Enter name of new branch: keep the default name  
OK


# Run PyCharm
- Open folder: SWMM-EPANET_User_Interface
- If you do not see the project files, use View/Tool Windows/Project.
- After getting the code using one of the options above:
- In PyCharm, in the Project view, right-click folder "src" and choose "Mark Directory As"/"Sources Root"
- Right-click the top item in the Project view "SWMM-EPANET_User_Interface..." and "Mark Directory As"/"Sources Root"
- File/Settings/Build, Execution, Deployment/Console/Python Console: check "Add source roots to PYTHONPATH", press OK.
- File/Settings/Project:.../Project Interpreter: choose ~\Anaconda2\python.exe, press OK.
- Wait while PyCharm searches through the Python folders. (Status is in bottom bar of PyCharm.)
- This can take a long time. You can look at code while this happens, but need to wait to run after it completes.
- Right-click “frmMain.py” in the Project window under src\ui, choose “Debug frmMain”
- Green “Play” button runs the last thing you chose to run, “Bug” button next to it runs in debug mode.

## Installing development environment for QGIS-integrated version:
1 First, install QGIS using the OSGeo4W installer from: https://www.qgis.org/en/site/forusers/download.html
1 Install in C:\OSGeo4W64 (adjust instructions below if not)
 Do not install SAGA or GRASS, only QGIS and its libraries.
 In OSgeo4W Setup, select packages (command line utilities) python core, python tools, OSGeo4W setup, 
 OSGeo4W shell, (desktop) qgis-full, (libs) setuptools
1 In Control Panel/System/Advanced/Environment Variables/User, set some variables:

    OSGEO4W_ROOT=C:\OSGeo4W64
    QGIS=C:\OSGeo4W64\apps\qgis
    QGIS_PREFIX_PATH=C:\OSGeo4W64\apps\qgis
    PATH=C:\OSGeo4W64\bin;C:\OSGeo4W64\apps\qgis\bin
    PYTHONHOME=C:\OSGeo4W64\apps\Python27
    PYTHONPATH=C:\OSGeo4W64\apps\qgis\python

1 Download NumPy:
    http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
    get the latest numpy+mkl that has cp27 and win_amd64 in the file name, for example:
    numpy-1.11.1+mkl-cp27-cp27m-win_amd64.whl

1 Download SciPy:
    http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
    get the latest scipy that has cp27 and win_amd64 in the file name, for example:
    scipy-0.18.0-cp27-cp27m-win_amd64.whl

1 Open an OSGeo4W Shell, and in it:

    python -m pip install --upgrade pip
    pip install qtconsole
    pip install enum34
    pip install matplotlib --upgrade
    It is fine if the following two uninstall commands fail:
    pip uninstall numpy
    pip uninstall scipy
    pip install numpy-file-downloaded-above.whl
    pip install scipy-file-downloaded-above.whl

In PyCharm:  
File/Settings/Project: SWMM/Project Interpreter:

    C:\OSGeo4W64\bin\python.exe

(press OK)
PyCharm will take some time to scan your Python installation. You can browse the source code while it does that.

# THIS IS THE END OF INSTRUCTIONS FOR NORMAL DEVELOPMENT SETUP
Below are specialized instructions for unusual situations:
## Code Documentation Generation
If you are going to generate documentation with Doxygen:  
The additional package doxypypy is recommended. (See https://github.com/Feneric/doxypypy.):

    pip install doxypypy

Create batch file ~\Anaconda2\Scripts\py_filter.bat containing one line:

    doxypypy -a -c %1
