# fix: draw lines on images where asked, and only there

Into marcomusy/vedo, base master, branch fix/image-drawing

`Image.add_line()` can draw a different line from the one asked for. It names the coordinates `x1, x2 = p1`, so the check that keeps the line inside the image compares the y coordinates with the width. On an image that is taller than wide, the line starts at the wrong height:

```python
import numpy as np
from vedo import Image

img = Image(np.zeros((40, 20, 3), dtype=np.uint8))
img.add_line([5, 30], [15, 35], c="#ff0000", lw=1)
print(img.tonumpy()[39 - 30, 5])  # the pixel at x=5, y=30
# before: [0 0 0]
# after:  [255   0   0]
```

I removed that check, since the canvas already clips the line at the border, and moving only one coordinate also changed the slope.

Two more problems in `add_line()`, `add_rectangle()` and `add_triangle()`:

- The canvas they draw on is not initialized. Where the memory happens to hold 255, single pixels far from the shape are colored too. The canvas is now cleared first.
- They raise a `ValueError` on grayscale images, and on RGBA images opened with `channels=4`. A grayscale image now becomes an RGB image, so that the color can be seen. An RGBA image keeps its opacity outside the shape.

The three methods shared the same 15 lines, so I moved these into two small helpers.

I added tests, which fail without the change, and a line in the changelog.

Assisted by Claude Code
