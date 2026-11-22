# GeoPandas

GeoPandas is the most popular open source library for parsing geospatial data in Python. As you can guess from the name, it extends the data types used by pandas (see “pandas” on page 403) and makes working with geospatial vector data similar to working with tabular data. It also enables operations in Python that would otherwise require a dedicated spatial database such as PostGIS.

A GeoDataFrame in GeoPandas looks a lot like a tabular DataFrame in pandas but with a special “geometry” column for the location data (Figure 17-2).

![](bbox=[0.23, 0.25, 0.6, 0.42])

Figure 17-2: The geometry column (boxed) distinguishes a GeoDataFrame from a DataFrame.

This geometry column bundles together both the type of geometric object (Table 17-2) and the coordinates (as longitude and latitude) needed to draw it.

| Geometry type | Description |
|---|---|
| Point | A point |
| MultiPoint | A set of points |
| LineString | A line segment |
| MultiLineString | A sequence of connected line segments |
| LinearRing | A closed collection of lines (zero-area polygon) |
| Polygon | A closed shape defined by a sequence of points |
| MultiPolygon | A collection of polygons |

GeoPandas uses not only pandas but several other important open source libraries to produce a simple and convenient framework for handling geospatial data. It relies on the capabilities of Shapely (https://pypi.org/project/Shapely/) for working with planar geometric shapes (such as street