A RenderId specifies a single render in the frame.  This can be a draw, clear, or any other GL call that performs work on the GPU.

Each RenderId specifies a single vertical bar on the bar chart.

As with other integer types in IFrameRetrace, RenderId has a mask in the high bits, to prevent RenderId values from being confused with other integer types like SelectionId or ExperimentId.  The RenderId class decorates the integer value with the mask.