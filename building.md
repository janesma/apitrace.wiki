Frameretrace adds ProtocolBuffers and some Qt packages as Apitrace prerequisites.

On Debian, you need to install at least:
* qtbase5-dev
* protobuf-compiler
* libdwarf-dev
* libprotobuf-dev
* libprocps-dev
* libpng16-dev
* qtbase5-dev
* qtdeclarative5-dev
* qml-module-qtquick-controls
* qml-module-qtquick-dialogs
* qml-module-qt-labs-settings
* qml-module-qt-labs-folderlistmodel
* qml-module-qtquick-controls2
* cmake
* g++

* TODO: qml packages are required at run-time

TODO: provide build instructions for windows.

Frameretrace uses the INTEL_performance_query extension which is implemented by Robert Bragg's patches to Mesa, libdrm, and the linux kernel:

* https://github.com/rib/drm.git  branch: wip/rib/oa-next
* https://github.com/rib/mesa.git branch: wip/rib/wip/rib/perf-query-fix-stats-2016-09-07
* https://github.com/rib/linux    branch: wip/rib/oa-next

INTEL_performance_query is supported on Windows by Intel's public OpenGL driver.  An internal "engineering" build of Intel's Windows OpenGL driver is necessary if you want to compare shader assembly code and metrics on Windows to Mesa's implementation.


