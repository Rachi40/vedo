# fix: let Volume.threshold() select a single value

Into marcomusy/vedo, base master, branch fix/threshold-single-value

To pick one label out of a segmented volume, it is natural to pass the same value as both limits. `Volume.threshold()` then returns without doing anything and gives no message:

```python
import numpy as np
from vedo import Volume

labels = Volume(np.array([[[0, 1], [2, 3]], [[3, 2], [1, 0]]]))
labels.threshold(above=2, below=2, replace=1, replace_value=0)
print(labels.tonumpy().ravel())
# before: [0 1 2 3 3 2 1 0]
# after:  [0 0 1 0 0 1 0 0]
```

Both limits are inclusive, so equal limits are a valid range. This removes the early return. The case `above > below` still logs its warning and skips.

I added a test, which fails without the change, and a line in the changelog.

Assisted by Claude Code
