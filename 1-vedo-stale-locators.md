# fix: reset the cached locators when the dataset is replaced

Into marcomusy/vedo, base master, branch fix/stale-locators

`find_cell()`, `closest_point()`, `intersect_with_line()` and the `find_cells_*()` methods build a locator on first use and keep it. Some methods replace the dataset without resetting the locator, so later searches still look in the old dataset and return wrong cell ids or points, without any warning:

```python
import numpy as np
from vedo import UnstructuredGrid

points = [[x, y, z] for z in range(5) for y in range(2) for x in range(2)]
voxels = [list(range(4 * i, 4 * i + 8)) for i in range(4)]
grid = UnstructuredGrid([points, voxels, [11] * 4])
grid.celldata["id"] = np.arange(4)

print(grid.find_cell([0.5, 0.5, 3.5]))  # 3
grid.threshold("id", above=2)
print(grid.ncells)                      # 2
print(grid.find_cell([0.5, 0.5, 3.5]))  # 3, but the cell is now number 1
```

The same happens on:

- the other grids and `Volume`, for example after `crop()`
- `Mesh`, after `triangulate()`, `split_polylines()` and `compute_normals(feature_angle=...)`
- `Points`, after `compute_connections()`, where `closest_point(n=2)` returned points that are not the closest

`_update()` of the grids and of `Volume` now resets the locators by default, as `Points._update()` already does, and the methods listed above no longer ask to keep them. Methods that only change data arrays still keep the locators.

I added tests for an unstructured grid, a volume, a mesh and a point cloud. They fail without the change. I also added a line to the changelog.

Assisted by Claude Code
