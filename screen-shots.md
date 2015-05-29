![open file dialog](http://i.imgur.com/GXcX4oW.png)

when trace is playing up to the frame, a progress bar is displayed
![progress bar during open](http://i.imgur.com/GRHtQqb.png)

The frame with final framebuffer displayed
![before render selection](http://i.imgur.com/V2vSZp7.png)

Selecting a render on the right results in just that render being issued.  (Frame renders played up to the selection, but a clear is issued before selected render)
![framebuffer for render](http://i.imgur.com/KSb3SzW.png)

Shaders for selected render are displayed.  IR/assembly content was culled using INTEL_DEBUG=fs,vs environment variables.
![vertex shader for render](http://i.imgur.com/UC5Ro3f.png)

![vertex shader - intermediate representation](http://i.imgur.com/wGDf6vP.png)

![vertex shader - assembly](http://i.imgur.com/zGM0MKj.png)

![vertex shader - assembly](http://i.imgur.com/zGM0MKj.png)

![fragment shader](http://i.imgur.com/RtQFExS.png)

![fragment shader - intermediate representation](http://i.imgur.com/hIK5UNo.png)

![fragment shader - simd8 assembly](http://i.imgur.com/kaJVG1Q.png)

![fragment shader - simd16 assembly](http://i.imgur.com/K5iTBsS.png)