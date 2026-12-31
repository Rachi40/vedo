# fix: keep orientation and opacity in Image.invert(), and enhance bright images

Into marcomusy/vedo, base master, branch fix/image-invert-enhance

`Image.invert()` turns grayscale images upside down, because `_get_img()` only flips the rows of color images by itself. `binarize()` already passes `flip=True` for this:

```python
import numpy as np
from vedo import Image

img = Image(np.array([[0, 0], [0, 100], [200, 200]], dtype=np.uint8))
print(img.tonumpy().tolist())
# [[200, 200], [0, 100], [0, 0]]
print(img.invert().tonumpy().tolist())
# before: [[255, 255], [255, 155], [55, 55]]
# after:  [[55, 55], [255, 155], [255, 255]]
```

Three related problems in the same methods:

- `invert()` also inverts the opacity of RGBA images opened with `channels=4`, so an opaque image becomes invisible.
- `binarize(threshold)` adds the opacity to the brightness of such images. For opaque pixels that is 85, so dark pixels pass the threshold too.
- `enhance()` centers the output range at half of its width instead of at its middle. An image with values from 180 to 220 comes out completely white. Images whose darkest pixel is 0 give the same result as before.

`Image` also stores a 2D array upside down when it is created from one, as the first output above shows. I left that as it is, since existing scripts may rely on it.

I added tests, which fail without the change, and a line in the changelog.

Assisted by Claude Code
