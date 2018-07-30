The server implementation of IFrameRetrace is in glframe_retrace.hpp / glframe_retrace.cpp.  Whenever possible, retrace commands are delegated to specialized classes.

glframe_state.hpp contains a state-tracking mechanism, that observes gl calls and keeps track of the GL.  For example, it tracks the active programe, and the shader source that was submitted to compile/link the program.

glframe_stderr.hpp contains a parser to handle debug messages on stderr.  For example, Mesa emits shader assemblies on stderr when a program is compiled.  The parser associates this data with the shader that is being compiled.

retrace/daemon/gldispatch/glframe_glhelper.hpp contains a dispatch mechanism for making GL calls other than the ones that ApiTrace makes.  For example, to set the ClearColor, the helper calls glXGetProcAddress (or similar) to get the proper glClearColor entry point.