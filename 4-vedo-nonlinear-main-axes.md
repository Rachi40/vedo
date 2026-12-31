# fix: return the main axes of the image in NonLinearTransform

Into marcomusy/vedo, base master, branch fix/nonlinear-main-axes

`compute_main_axes()` is documented to return the axes of the ellipsoid that is the image of the unit sphere. `NonLinearTransform` returns axes with the right lengths but the wrong directions, unless the matrix is symmetric. For the same transformation it disagrees with `LinearTransform`:

```python
import numpy as np
from vedo import LinearTransform, NonLinearTransform

matrix = [[1, 1.5, 0], [0, 1, 0], [0, 0, 3]]
source = np.array([[0, 0, 0], [1, 0, 0], [0, 1, 0], [0, 0, 1], [1, 1, 1]])
target = source @ np.transpose(matrix)

print(LinearTransform(matrix).compute_main_axes()[1])
# [-1.789 -0.894  0.   ]
print(NonLinearTransform(source_points=source, target_points=target).compute_main_axes()[1])
# before: [-0.894 -1.789  0.   ]
# after:  [ 1.789  0.894  0.   ], the same axis (its sign is arbitrary)
```

The method stores the image of each unit vector as a row, so its matrix is the transposed jacobian, and the product was taken in the wrong order. That gives the axes in the source space.

The existing test uses a diagonal matrix, where both orders agree. I added one with a matrix that is not symmetric, which fails without the change, and a line in the changelog.

Assisted by Claude Code
