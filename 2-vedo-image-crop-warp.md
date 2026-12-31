# fix: Image.crop(pixels=True) and Image.warp(transform=...) crashed

Into marcomusy/vedo, base master, branch fix/image-crop-warp

Two methods of `Image` fail with arguments that their docstrings describe:

```python
import numpy as np
from vedo import Image, LinearTransform

img = Image(np.zeros((40, 20, 3), dtype=np.uint8))
img.clone().crop(top=10, pixels=True)
# before: TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
# after:  the image without its 10 upper rows

shift = LinearTransform().translate([2, 0, 0])
img.clone().warp(transform=shift.T)
# before: UnboundLocalError: cannot access local variable 'parents' ...
# after:  the shifted image
```

- `crop()` treats margins that are not given as 0, as it already does without `pixels=True`.
- `warp()` defines `parents` in both cases. It also accepts a `LinearTransform` or `NonLinearTransform`, not only the VTK object inside it. I added to the docstring in which direction the transform is applied.

I added tests, which fail without the change, and a line in the changelog.

Assisted by Claude Code
