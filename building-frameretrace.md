Frameretrace adds ProtocolBuffers and some Qt/qml packages as Apitrace prerequisites.

It also requires Qt 5.7 or later.

## Building (Linux)
### Build requirements

On Debian, you need to install at least:
* qtbase5-dev
* protobuf-compiler
* libdwarf-dev
* libprotobuf-dev
* libprocps-dev
* libpng16-dev (or libpng-dev >1.6)
* pkg-config
* qtbase5-dev
* qtdeclarative5-dev
* qml-module-qt-labs-settings
* qml-module-qt-labs-folderlistmodel
* qml-module-qtquick-controls
* qml-module-qtquick-dialogs
* qml-module-qtquick-controls2
* cmake
* g++

Mesa v17.2 or later and Linux Kernel v4.13 or later are also required.

#### Compiling frameretrace
Run the following commands from the `apitrace` directory:

 `cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo`

 `make -C build`

#### Compiling frameretrace_server
To make only the frameretrace_server (eg: for embedded targets) use:

 `make -C build frameretrace_server`

#### Binaries
All compiled executables will be located in the `apitrace/build` directory.

#### Build Notes
This is basically the same process as building upstream apitrace. More detailed instructions can be found in `apitrace/docs/INSTALL.markdown`

If you have issues building from git after using `git fetch` to update to the latest code, try:

 `git clean -fXd; git clean -nxd`

This will remove any files and directories that aren't part of the git tree (eg: build output, configuration files, etc).

### Runtime requirements
On Debian, the following qt/qml packages are required for frameretrace (runtime):
* libqt5concurrent5
* libqt5opengl5
* qml
* qml-module-qt-labs-settings
* qml-module-qt-labs-folderlistmodel
* qml-module-qtquick-controls
* qml-module-qtquick-dialogs
* qml-module-qtquick-controls2
* qml-module-qtquick-templates2

## Building on Windows

Download and install software that cannot be installed via chocolatey:

 * Qt for your visual studio version.  
 * DirectX SDK

Windows compilation is made easier by using chocolatey for installing most dependencies.  You may have to specify the paths for these commands, but basically you want to:

    > chocolatey install directx windows-sdk-10.0 cmake git python2 protoc
    > git clone https://github.com/janesma/apitrace.git
    > mkdir apitrace\build
    > cd apitrace/build
    > cmake -G "Visual Studio 14 2015" -A x64 ..

## Notes
Frameretrace uses the INTEL_performance_query extension which is implemented by recent Mesa and Linux:

* Mesa: version 17.2 or later
* Linux: version 4.13 or later

INTEL_performance_query is also supported on Windows by Intel's public OpenGL driver.  An internal "engineering" build of Intel's Windows OpenGL driver is necessary if you want to compare shader assembly code and metrics on Windows to Mesa's implementation.

Pass -DENABLE_WAFFLE=ON to CMake to enable FrameRetrace tests.

