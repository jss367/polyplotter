# polyplotter:  Versatile Polygon Plotting

The `polyplotter` package provides a convenient and flexible way to plot various geometric data structures as polygons in Python. It seamlessly integrates with NumPy arrays, Shapely geometric objects, dictionaries, lists, Well-Known Text (WKT) strings, and tuples, making your geospatial plotting tasks easier.


## Installation

```bash
pip install polyplotter 
```

## Plotting a polygon

Pass an ordered list of `(x, y)` vertices to `plotpoly`. The last vertex
connects back to the first. The y-axis points down by default, as it does
in image coordinates. Use `invert_y=False` for a conventional plot.

```python
from polyplotter import plotpoly

triangle = [(0, 0), (4, 0), (2, 3)]
plotpoly(triangle, invert_y=False)
```

### Equivalent inputs

Each of these calls draws the same triangle in a separate figure.

```python
import numpy as np
from shapely.geometry import Polygon
from polyplotter import plotpoly

points = [(0, 0), (4, 0), (2, 3)]
plotpoly(np.array(points))                  # An array with shape (n, 2)
plotpoly(([0, 4, 2], [0, 0, 3]))            # Separate x and y sequences
plotpoly(Polygon(points))                   # A Shapely polygon
plotpoly("POLYGON ((0 0, 4 0, 2 3, 0 0))")  # A closed WKT ring
```

A **list of tuples** gives one pair per vertex. A **tuple of two lists
or arrays** gives all x coordinates first, then all y coordinates. Use
equal-length sequences so that every coordinate has a partner.

### Multiple polygons and holes

Use a dictionary of vertex lists, a list of Shapely polygons, a list of
WKT strings, a `MultiPolygon` or a `GeometryCollection` of polygons. Keep
each list to one input type. Dictionary keys are not plotted as labels.

```python
from shapely.geometry import GeometryCollection, MultiPolygon, Polygon
from polyplotter import plotpoly

west = [(0, 0), (4, 0), (4, 4), (0, 4)]
east = [(5, 0), (7, 0), (6, 2)]
hole = [(1, 1), (2, 1), (2, 2), (1, 2)]
a = Polygon(west, holes=[hole])
b = Polygon(east)

plotpoly({"west": west, "east": east})  # Exterior rings only
plotpoly([a, b])                         # The hole is drawn in red
plotpoly([a.wkt, b.wkt])
plotpoly(MultiPolygon([a, b]))
plotpoly(GeometryCollection([a, b]))
```
