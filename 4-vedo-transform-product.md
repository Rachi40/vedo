# fix: do not change A when computing A * B of two LinearTransform

Into marcomusy/vedo, base master, branch fix/transform-product

`A * B` returns the product of two transformations, but it also stores the product in `A`. Using `A` again then gives a wrong result without any warning:

```python
from vedo import LinearTransform

A = LinearTransform().translate([1, 0, 0])
B = LinearTransform().scale(2)
C = A * B
print(C.transform_point([1, 1, 1]))  # [3. 2. 2.]
print(A.transform_point([1, 1, 1]))
# before: [3. 2. 2.]
# after:  [2. 1. 1.]
```

The product is now computed on a copy of `A`. `concatenate()` still works in place, as its return value and its example suggest.

I added a test, which fails without the change, and a line in the changelog.

Assisted by Claude Code
