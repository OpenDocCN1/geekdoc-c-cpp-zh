+   before array merging:

```
contexpr int num_points = 32'768;
static double x[num_points]; // x coordinates
static double y[num_points]; // y coordinates
static double z[num_points]; // z coordinates
```

+   after array merging:

```
contexpr int num_points = 32'768;
struct Point {
    double x; // x coordinate
    double y; // y coordinate
    double z; // z coordinate
};
static Point p[num_points];
```

+   x, y, and z coordinates of particular point likely to be accessed together

+   use array of aggregate type instead of three separate arrays in order to improve spatial locality and reduce potential conflicts