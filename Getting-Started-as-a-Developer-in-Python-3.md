Windows is the original development platform and is the one documented here. If you are developing on another platform, please use these instructions as a starting point and share with us the particular steps needed on your platform.

# Install software to access GitHub #
There are several options available, some with command-line access and others with Explorer shell integration or stand-alone GUIs. You can download git software from https://git-scm.com/downloads. 

# Install PyCharm Community IDE #
https://www.jetbrains.com/pycharm/download/
You can download the 'Community' version. There is no need for the professional version.
In addition to PyCharm, you can use your favorite Python development environment.

# Install QGIS #

1. Visit https://qgis.org/en/site/forusers/download.html and under "Download for Windows", click the "OSGeo4W Network Installer (64bit)" to download the "osgeo4w-setup-x86_64.exe" installer program

2. Run the installer and choose "Express Desktop Install" and then accept all default settings to install the latest QGIS desktop application and all necessary libraries. We don't recommend install to a remote network directory.

3. In Control Panel/System/Advanced/Environment Variables/User, set some variables: (Note: PATH will likely already have a value. You can keep this value by putting the new value first, then a semicolon, then the existing value. Remove any existing parts of the path that reference Anaconda or Python.)

    OSGEO4W_ROOT=C:\OSGeo4W64  
    QGIS=C:\OSGeo4W64\apps\qgis  
    QGIS_PREFIX_PATH=C:\OSGeo4W64\apps\qgis  
    PATH=C:\OSGeo4W64\bin;C:\OSGeo4W64\apps\qgis\bin  
    PYTHONHOME=C:\OSGeo4W64\apps\Python36  
    PYTHONPATH=C:\OSGeo4W64\apps\qgis\python  

At this point, check out the code base from the 'dev-ui-py3qt5' branch from the repo, you should be able to open the project from PyCharm.

You might need to install additional libraries such as Numpy, Scipy, and Pandas, which can be installed from within PyCharm :
.     Download NumPy as a package from:
    http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
    get the latest numpy+mkl that has cp27 and win_amd64 in the file name, for example:
    numpy-1.11.1+mkl-cp27-cp27m-win_amd64.whl

1. Download SciPy as a package from:
    http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
    get the latest scipy that has cp27 and win_amd64 in the file name, for example:
    scipy-0.18.0-cp27-cp27m-win_amd64.whl

1. Download Pandas as a package from:
    http://www.lfd.uci.edu/~gohlke/pythonlibs/#pandas
    get the latest that has cp27 and win_amd64 in the file name, for example:
    pandas-0.19.0-cp27-cp27m-win_amd64.whl

1. Open an OSGeo4W Shell using the icon the installer created on the desktop. Ignore insecure platform warnings and issue the following commands:  
python -m pip install --upgrade pip  
pip install qtconsole  
pip install enum34  
pip install matplotlib --upgrade  
It is fine if the following two uninstall commands fail:  
pip uninstall numpy  
pip uninstall scipy  
pip install numpy- filename downloaded above.whl  
pip install scipy- filename downloaded above.whl
pip install pandas- filename downloaded above.whl  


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

- In PyCharm, if you do not see the project files, use View/Tool Windows/Project.
- In the Project view, right-click folder "src" and choose "Mark Directory As"/"Sources Root"
- Right-click the top item in the Project view "SWMM-EPANET_User_Interface..." and "Mark Directory As"/"Sources Root"
- File/Settings/Build, Execution, Deployment/Console/Python Console: check "Add source roots to PYTHONPATH", press OK.
- File/Settings/Project:.../Project Interpreter: choose C:\OSGeo4W64\bin\python.exe, press OK.
- Wait while PyCharm searches through the Python folders. (Status is in bottom bar of PyCharm.)
- This can take a long time. You can look at code while this happens, but need to wait to run after it completes.
- In the Project window under src\ui Right-click “SWMM/frmMainSWMM.py” or EPANET/frmMainEPANET, and choose Debug.
- Green “Play” button runs the last thing you chose to run, “Bug” button next to it runs in debug mode.    

# THIS IS THE END OF INSTRUCTIONS FOR NORMAL DEVELOPMENT SETUP
Below are specialized instructions for unusual situations:
## Code Documentation Generation
If you are going to generate documentation with Doxygen:  
The additional package doxypypy is recommended. (See https://github.com/Feneric/doxypypy.):

    pip install doxypypy

Create batch file ~\Anaconda2\Scripts\py_filter.bat containing one line:

    doxypypy -a -c %1
