![open file dialog](http://i.imgur.com/GXcX4oW.png)

when trace is playing up to the frame, a progress bar is displayed
![progress bar during open](http://i.imgur.com/GRHtQqb.png)

Selecting a set of renders in the bar graph displays images for all attached framebuffers at the selection, with optional highlighting.
![Multiple render targets](http://i.imgur.com/kRFnvGX.png)

Shaders for selected render are displayed and editable.  IR/assembly content was culled using INTEL_DEBUG=fs,vs environment variables.  Editing shaders allows recompile for new metrics/render targets.
![vertex shader for render](http://i.imgur.com/UC5Ro3f.png)

![vertex shader - intermediate representation](http://i.imgur.com/wGDf6vP.png)

![vertex shader - assembly](http://i.imgur.com/zGM0MKj.png)

![vertex shader - assembly](http://i.imgur.com/zGM0MKj.png)

![fragment shader](http://i.imgur.com/RtQFExS.png)

![fragment shader - intermediate representation](http://i.imgur.com/hIK5UNo.png)

![fragment shader - simd8 assembly](http://i.imgur.com/kaJVG1Q.png)

![fragment shader - simd16 assembly](http://i.imgur.com/K5iTBsS.png)