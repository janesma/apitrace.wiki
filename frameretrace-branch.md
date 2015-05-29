The frameretrace branch of Apitrace is a proof-of-concept effort to create a frame-analysis UI based on Apitrace.  Limiting retrace to a single frame allows the user to repeatedly and rapidly play the frame's calls without retracing the whole trace file.  

Apitrace has a nice ui (qapitrace) which provides access many aspects of a trace file.  Unfortunately, the command-line interface to the retrace tool limits the usability of qapitrace.  Accessing details for a frame or api call results in a full playback of the trace, which can be time consuming.  The process of debugging or optimizing a trace often requires exploration of the trace file, which is hampered by the slow retrace.

frameretrace creates a server process which exposes a socket to the UI.  The server process accepts retrace commands over the socket, and provides the results back to the UI.  When the server process is launched, it opens the trace file and retraces all commands up to the specified frame.

The UI commands the server process to retrace from the beginning of the frame to a specified draw call and provide results (framebuffer images, bound state, etc) back to the UI.  This is generally safe to do because of the repeatable nature of GL commands within a frame boundary.

The workflow for frameretrace is intended to be similar to GPA Frame Analyzer for DirectX, a widely used frame debug/optimization tool.  Some descriptions of Frame Analyzer features can be seen here:

http://gpa.helpmax.net/en/intel-graphics-performance-analyzers-help/intel-gpa-frame-analyzer/introduction-to-the-intel-gpa-frame-analyzer/

[[frameretrace use cases]]

[[screen shots]]

[[design considerations]]