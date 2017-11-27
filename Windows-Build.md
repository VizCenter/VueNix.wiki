## Prerequisites : 

* Windows Operating System (for now)
* [CMake](https://cmake.org/files/v3.10/cmake-3.10.0-rc2-win32-x86.msi)
* [Qt 5.9](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)
* [Visual Studio 2015](https://my.visualstudio.com/Downloads?q=visual%20studio%202015&wt.mc_id=o~msft~vscom~older-downloads)
* [Git](https://git-scm.com/download/win)
* [OpenVR](https://github.com/ValveSoftware/openvr/archive/master.zip)

## Compilation

Open git-bash application and create/change directory to the required folder

    # mkdir VueNix.pv
    # cd Vuenix.pv

Clone VueNix.pv source into VueNix.pv source directory

    # git clone git@github.com:nixz/VueNix.pv.git

Make a build directory

    # mkdir build

Run cmake-gui set the source and build directories to the corresponding source directory (/path/to/VueNix.pv/VueNix.pv) and build directory (/path/to/VueNix.pv/build)

[[https://github.com/nixz/VueNix.pv/blob/master/images/CMakeConfig.PNG]]

Add path to QT 

[[https://github.com/nixz/VueNix.pv/blob/master/images/CMakeQt5.PNG]]

Add path to OpenVR. Check and fill the following fields in CMake-gui

[[https://github.com/nixz/VueNix.pv/blob/master/images/CMakeOpenVR.PNG]]

Configure and Generate by clicking the configure and generate button on the CMake-gui

[[https://github.com/nixz/VueNix.pv/blob/master/images/CMakeConfigGenerate.PNG]]

Load project in Visual Studio and build by clicking on Open Project button

