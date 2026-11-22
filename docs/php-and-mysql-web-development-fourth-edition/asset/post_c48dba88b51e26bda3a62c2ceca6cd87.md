
Produces a MULTILINESTRING value from its WKT value.

- MPOINTFROMTEXT(wkt_expr[, srid])
- MULTIPOINTFROMTEXT(wkt_expr, srid)

Produces a MULTIPOINT value from its WKT value.

- MPOLYFROMTEXT(wkt_expr[, srid])
- MULTIPOLYGONFROMTEXT(wkt_expr, srid)

Produces a MULTIPOLYGON value from its WKT value.

- POINTFROMTEXT(wkt_expr[, srid])

Produces a POINT value from its WKT value.

- POLYFROMTEXT(wkt_expr[, srid])
- POLYGONFROMTEXT(wkt_expr, srid)

Produces a POLYGON value from its WKT value.

Unimplemented functions. The OpenGIS specification describes optional functions EMPTYPOLYGON() and EMPOLYFROMTEXT() for creating geometries from WKT values. MySQL does not implement these functions.

The following functions take a geometry in internal format and return the corresponding value in Well-Known Binary format:

- ASBINARY(geom)
- ASWKB(geom)

The following functions take a geometry in internal format and return the corresponding value in Well-Known Text format:

- ASTEXT(geom)
- ASWKT(geom)

## C.2.9.2 Spatial Property Functions

The following functions take a spatial value geom of any type in internal format and return a property of the value.

- DIMENSION(geom)

Returns the dimension of the geometry. Dimension values have the meanings shown in the following table.

| Dimension | Meaning |
|---|---|
| -1 | Empty geometry |
| 0 | Geometry with no length or area |
| 1 | Geometry with a non-zero length and zero area |
| 2 | Geometry with a non-zero area |

Examples: A POINT has a dimension of 0, a LINESTRING has a dimension of 1, and a POLYGON has a dimension of 2.

- ENVELOPE(geom)
  Returns a POLYGON representing the minimum bounding rectangle of the geometry.

- GEOMETRYTYPE(geom)
  Returns the spatial type of the geometry as a string.
  GEOMETRYTYPE(GEOMFROMTEXT('LINESTRING(1 1,2 2)')) → 'LINESTRING'

- SRID(geom)
  Returns the spatial reference ID of the geometry as an integer.

Unimplemented functions. The OpenGIS specification also defines the following general spatial property functions, but MySQL does not implement them: BOUNDARY(), IS EMPTY(), and IS SIMPLE().

The following functions take a spatial POINT value pt in internal format and return a property of the value.

- X(pt)
  Returns the X-coordinate of the point as a double-precision number.

- Y(pt)
  Returns the Y-coordinate of the point as a double-precision number.

The following functions take a spatial LINESTRING value ls in internal format and return a property of the value.

- ENDPOINT(ls)
  Returns the end point (final point) of ls as a POINT value.

- GLENGTH(ls)
  Returns the length of ls as a double-precision value.

- ISCLOSED(ls)
  Returns 1 if ls is closed, 0 if it is not, and -1 if it is NULL. A closed LINESTRING is one for which the starting point and end point are the same.

- NUMPOINTS(ls)
  Returns the number of points in ls.

- POINTN(ls, n)
  Returns the n-th point in ls as a POINT value. Points are numbered beginning with 1.

- STARTPOINT(ls)
  Returns the starting point (first point) of ls as a POINT value.

Unimplemented function. The OpenGIS specification also defines the following LINESTRING property function, but MySQL does not implement it: ISRING().

The following functions take a spatial MULTILINESTRING value mls in internal format and return a property of the value.

- GLENGTH(mls)
  Returns the length of mls as a double-precision value. The length of a MULTILINESTRING value mls is the sum of its constituent LINESTRING values.

- ISCLOSED(mls)
  Returns 1 if mls is closed, 0 if it is not, and -1 if it is NULL. A closed MULTILINESTRING is one for which the starting point and end point are the same for each of its constituent LINESTRING values.

The following functions take a spatial POLYGON value poly in internal format and return a property of the value.

- AREA(poly)
  Returns the area of poly as a double-precision number.

- EXTERIORRING(poly)
  Returns the exterior ring of poly as a LINESTRING value.

- INTERIORRINGN(poly, n)
  Returns the n-th interior ring of poly as a LINESTRING value. Rings are numbered beginning with 1.

- NUMINTERIORRINGS(poly)
  Returns the number of interior rings in poly.

The following function takes a spatial MULTIPOLYGON value mpoly in internal format and returns a property of the value.

- AREA(mpoly)
  Returns the area of mpoly as a double-precision number.

Unimplemented functions. The OpenGIS specification also defines the following MULTIPOLYGON property functions, but MySQL does not implement them: CENTROID(), POLYGONSURFACE().

The following functions take a spatial GEOMETRYCOLLECTION value gc in internal format and return a property of the value.

- GEOMETRYN(gc, n)
  Returns the n-th geometry of gc. The type of the return value depends on what the n-th geometry is. Geometries are numbered beginning with 1.

- NUMGEOMETRIES(gc)
  Returns the number of geometries in gc.

## C.2.9.3 Spatial Relationship Functions

MySQL implements the following functions for testing spatial relationships between two geometries `geom1` and `geom2` in internal spatial format. These functions are based on the minimum bounding rectangle (MBR) of each geometry value.

- **MBRCONTAINS(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangle of `geom1` contains the minimum bounding rectangle of `geom2`, 0 if it does not.

- **MBRDISJOINT(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangles of `geom1` and `geom2` are disjoint, 0 if they are not. Geometries are disjoint if they do not intersect.

- **MBREQUAL(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangles of `geom1` and `geom2` are equal, 0 if they are not.

- **MBRINTERSECTS(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangles of `geom1` and `geom2` intersect, 0 if they do not.

- **MBROVERLAPS(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangles of `geom1` and `geom2` overlap, 0 if they do not.

- **MBRTOUCHES(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangles of `geom1` and `geom2` touch, 0 if they do not.

- **MBRWITHIN(`geom1`, `geom2`)**
  Returns 1 if the minimum bounding rectangle of `geom1` is within the minimum bounding rectangle of `geom2`, 0 if it does not.

The OpenGIS specification defines the following functions for testing spatial relationships. MySQL currently implements them the same way as the corresponding MBR-based functions.

- `CONTAINS(geom1, geom2)`
- `DISJOINT(geom1, geom2)`
- `EQUALS(geom1, geom2)`
- `INTERSECTS(geom1, geom2)`
- `OVERLAPS(geom1, geom2)`
- `TOUCHES(geom1, geom2)`
- `WITHIN(geom1, geom2)`

Unimplemented functions. The OpenGIS specification also defines these spatial-relationship functions, which are not implemented: CROSSES(), DISTANCE(), and RELATED().

## C.2.10 XML Functions

The functions in this section enable a string representing an XML fragment to be processed with an XPath expression to extract text from the fragment or return the fragment with a matched element replaced by another string.

The XML string arguments to these functions must contain tags that are properly balanced and nested.

These functions use XPath 1.0. For general information about XPath, see the specification at http://www.w3.org/TR/xpath. There are some limitations on XPath support. See the MySQL Reference Manual for the current restrictions.

- EXTRACTVALUE(xml_frag, xpath_expr)

Applies the XPath expression to evaluate the XML string and returns the content of the first text node from the element matched by the expression. If the expression matches multiple elements, the result is the first text node from each of the matched elements concatenated with spaces between.

```
EXTRACTVALUE('<a><b>B</b></a>', '/a/b') -> 'B'
EXTRACTVALUE('<a><b>B</b><c>C</c></a>', '/a/b') -> 'B C'
```

If there is no match, the result is the empty string (the same as if there is a match for an element with no text content).

UPDATEXML() was introduced in MySQL 5.1.5.

- UPDATEXML(xml_str1, xpath_expr, xml_str2)

Applies the XPath expression to evaluate the XML string, replaces the matched element with xml_new, and returns the result. If the expression matches nothing or matches multiple elements, the XML string is returned without modification.

UPDATEXML() was introduced in MySQL 5.1.5.

## C.2.11 Miscellaneous Functions

The functions in this section do not fall into any of the categories in the preceding sections.

- BENCHMARK(n, expr)

Evaluates the expression expr repetitively n times. BENCHMARK() is something of an unusual function in that it is intended for use within the mysql client program. Its return value is always 0, and thus of no use. The value of interest is the elapsed time that mysql displays following the result of the query:
