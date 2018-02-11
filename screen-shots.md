FrameRetrace was demonstrated at FOSDEM 2018.  To see the latest capabilities, watch the presentation (demo starts around 10:00):

 https://fosdem.org/2018/schedule/event/apitrace/

![open file dialog](http://i.imgur.com/GXcX4oW.png)

when trace is playing up to the frame, a progress bar is displayed
![progress bar during open](http://i.imgur.com/GRHtQqb.png)

Selecting a set of renders in the bar graph displays images for all attached framebuffers at the selection, with optional highlighting.
![Multiple render targets](http://i.imgur.com/kRFnvGX.png)

Shaders for selected render are displayed and editable.  IR/assembly content was culled using INTEL_DEBUG=fs,vs environment variables.  Editing shaders allows recompile for new metrics/render targets.
![vertex shader for render](http://i.imgur.com/UC5Ro3f.png)

![vertex shader - intermediate representation](http://i.imgur.com/wGDf6vP.png)

![vertex shader - assembly](http://i.imgur.com/zGM0MKj.png)

AUB is Intel's disassembly for batches as sent to the GPU.  Most AUB tools dump many gigabytes of data.   With a small patch to Mesa, FrameRetrace will show the AUB for selected renders.:
![aub format](http://i.imgur.com/yiLN6fG.png)

Uniform constants for the selected renders:
![uniform constants](http://i.imgur.com/VLNTK9l.png)