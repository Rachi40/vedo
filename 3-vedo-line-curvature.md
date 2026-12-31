# fix: compute the curvature of lines that do not lie in the xy plane

Into marcomusy/vedo, base master, branch fix/line-curvature

`Line.curvature()` multiplies the curvature by the sign of the z component of a cross product. For a line in a vertical plane that component is 0, so the curvature is 0 everywhere, and `compute_curvature()` colors the line as if it were straight:

```python
import numpy as np
from vedo import Line

t = np.linspace(0, 5, 200)
x, y, zero = 2 * np.cos(t), 2 * np.sin(t), 0 * t
print(Line(np.c_[x, y, zero]).curvature()[100])  # -0.5
print(Line(np.c_[x, zero, y]).curvature()[100])  # 0.0 before, 0.5 after
```

The curvature is now negated only where the z component is negative. Lines near the xy plane keep their sign. For a vertical line the sign has no meaning, as the docstring already says that it assumes a line close to the xy plane, but the size is now right.

I added a test with an arc in each of the three planes. Two of the three cases fail without the change. I also added a line to the changelog.

Assisted by Claude Code
