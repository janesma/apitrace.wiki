Frameretrace adds ProtocolBuffers and some Qt/qml packages as Apitrace prerequisites.

It also requires Qt 5.7 or later.

On Debian, to build you need to install at least:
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

To compile, run the following commands from the apitrace directory:

 `cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo`

 `make -C build`

Note: This is the same as building upstream apitrace. More detailed instructions can be found in `apitrace/docs/INSTALL.markdown`

Executables will be located in the `apitrace/build` directory.

On Debian, the following qt/qml packages are required for Runtime:
* libqt5concurrent5
* libqt5opengl5
* qml
* qml-module-qt-labs-settings
* qml-module-qt-labs-folderlistmodel
* qml-module-qtquick-controls
* qml-module-qtquick-dialogs
* qml-module-qtquick-controls2
* qml-module-qtquick-templates2

TODO: provide build instructions for windows.

Frameretrace uses the INTEL_performance_query extension which is implemented by recent Mesa and Linux:

* Mesa: version 17.2 or later
* Linux: version 4.13 or later

INTEL_performance_query is supported on Windows by Intel's public OpenGL driver.  An internal "engineering" build of Intel's Windows OpenGL driver is necessary if you want to compare shader assembly code and metrics on Windows to Mesa's implementation.

Past -DENABLE_WAFFLE=ON to CMake to enable FrameRetrace tests.

