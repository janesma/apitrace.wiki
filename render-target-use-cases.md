For the selected render, the associated render target image will be displayed, with the following options:

 * DONE: the user may clear the framebuffer target before rendering, so the render target shows only the pixels rendered.  Otherwise the render target image will show all pixels drawn up to the selected render.

 * DONE: the user may choose to have the selected render rasterize the pixels in a highlighted color, to clearly identify them.

 * DONE: the user may display the depth buffer instead of the color buffer, if it exists.

 * DONE: changes to state, uniforms, and shaders immediately re-render the displayed image based on updated inputs.

 * DONE: Pixels will optionally be drawn with a color highlighting overdraw

 * Pixels will be optionally drawn with a color showing the gpu cost of each pixel

 * Pixel history will allow the user to select all renders that rendered to the pixel under the mouse
