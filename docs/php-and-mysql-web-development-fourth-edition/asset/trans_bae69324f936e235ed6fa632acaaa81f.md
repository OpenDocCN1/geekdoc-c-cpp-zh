

从其 WKT 值生成 MULTILINESTRING 值。

- MPOINTFROMTEXT(wkt_expr[, srid])
- MULTIPOINTFROMTEXT(wkt_expr, srid)

从其 WKT 值生成 MULTIPOINT 值。

- MPOLYFROMTEXT(wkt_expr[, srid])
- MULTIPOLYGONFROMTEXT(wkt_expr, srid)

从其 WKT 值生成 MULTIPOLYGON 值。

- POINTFROMTEXT(wkt_expr[, srid])

从其 WKT 值生成 POINT 值。

- POLYFROMTEXT(wkt_expr[, srid])
- POLYGONFROMTEXT(wkt_expr, srid)

从其 WKT 值生成 POLYGON 值。

未实现的函数。OpenGIS 规范描述了可选函数 EMPTYPOLYGON() 和 EMPOLYFROMTEXT()，用于从 WKT 值创建几何。MySQL 不实现这些函数。

以下函数采用内部格式的几何，并返回对应的 Well-Known Binary 格式值：

- ASBINARY(geom)
- ASWKB(geom)

以下函数采用内部格式的几何，并返回对应的 Well-Known Text 格式值：

- ASTEXT(geom)
- ASWKT(geom)

## C.2.9.2 空间属性函数

以下函数采用内部格式的任意类型空间值 geom，并返回该值的一个属性。

- DIMENSION(geom)

返回几何的维度。维度值的含义如下表所示。

| 维度 | 含义 |
|---|---|
| -1 | 空几何 |
| 0 | 没有长度或面积的几何 |
| 1 | 具有非零长度和零面积的几何 |
| 2 | 具有非零面积的几何 |

示例：POINT 的维度为 0，LINESTRING 的维度为 1，POLYGON 的维度为 2。

- ENVELOPE(geom)
  返回表示几何最小边界矩形的 POLYGON。

- GEOMETRYTYPE(geom)
  以字符串形式返回几何的空间类型。
  GEOMETRYTYPE(GEOMFROMTEXT('LINESTRING(1 1,2 2)')) → 'LINESTRING'

- SRID(geom)
  以整数形式返回几何的空间参考 ID。

未实现的函数。OpenGIS 规范还定义了以下通用空间属性函数，但 MySQL 不实现它们：BOUNDARY()、IS EMPTY() 和 IS SIMPLE()。

以下函数采用内部格式的空间 POINT 值 pt，并返回该值的一个属性。

- X(pt)
  以双精度数字形式返回点的 X 坐标。

- Y(pt)
  以双精度数字形式返回点的 Y 坐标。

以下函数采用内部格式的空间 LINESTRING 值 ls，并返回该值的一个属性。

- ENDPOINT(ls)
  以 POINT 值形式返回 ls 的终点（最后一个点）。

- GLENGTH(ls)
  以双精度值形式返回 ls 的长度。

- ISCLOSED(ls)
  如果 ls 是闭合的则返回 1，如果不是则返回 0，如果是 NULL 则返回 -1。闭合的 LINESTRING 是指起点和终点相同的 LINESTRING。

- NUMPOINTS(ls)
  返回 ls 中的点数。

- POINTN(ls, n)
  以 POINT 值形式返回 ls 中的第 n 个点。点从 1 开始编号。

- STARTPOINT(ls)
  以 POINT 值形式返回 ls 的起点（第一个点）。

未实现的函数。OpenGIS 规范还定义了以下 LINESTRING 属性函数，但 MySQL 不实现它：ISRING()。

以下函数采用内部格式的空间 MULTILINESTRING 值 mls，并返回该值的一个属性。

- GLENGTH(mls)
  以双精度值形式返回 mls 的长度。MULTILINESTRING 值 mls 的长度是其组成 LINESTRING 值的总和。

- ISCLOSED(mls)
  如果 mls 是闭合的则返回 1，如果不是则返回 0，如果是 NULL 则返回 -1。闭合的 MULTILINESTRING 是指其每个组成 LINESTRING 值的起点和终点相同的 MULTILINESTRING。

以下函数采用内部格式的空间 POLYGON 值 poly，并返回该值的一个属性。

- AREA(poly)
  以双精度数字形式返回 poly 的面积。

- EXTERIORRING(poly)
  以 LINESTRING 值形式返回 poly 的外环。

- INTERIORRINGN(poly, n)
  以 LINESTRING 值形式返回 poly 的第 n 个内环。环从 1 开始编号。

- NUMINTERIORRINGS(poly)
  返回 poly 中内环的数量。

以下函数采用内部格式的空间 MULTIPOLYGON 值 mpoly，并返回该值的一个属性。

- AREA(mpoly)
  以双精度数字形式返回 mpoly 的面积。

未实现的函数。OpenGIS 规范还定义了以下 MULTIPOLYGON 属性函数，但 MySQL 不实现它们：CENTROID()、POLYGONSURFACE()。

以下函数采用内部格式的空间 GEOMETRYCOLLECTION 值 gc，并返回该值的一个属性。

- GEOMETRYN(gc, n)
  返回 gc 的第 n 个几何。返回值的类型取决于第 n 个几何是什么。几何从 1 开始编号。

- NUMGEOMETRIES(gc)
  返回 gc 中几何的数量。

## C.2.9.3 空间关系函数

MySQL 实现了以下函数，用于测试内部空间格式中两个几何 `geom1` 和 `geom2` 之间的空间关系。这些函数基于每个几何值的最小边界矩形 (MBR)。

- **MBRCONTAINS(`geom1`, `geom2`)**
  如果 `geom1` 的最小边界矩形包含 `geom2` 的最小边界矩形，则返回 1，否则返回 0。

- **MBRDISJOINT(`geom1`, `geom2`)**
  如果 `geom1` 和 `geom2` 的最小边界矩形不相交，则返回 1，否则返回 0。如果几何不相交，则它们不相交。

- **MBREQUAL(`geom1`, `geom2`)**
  如果 `geom1` 和 `geom2` 的最小边界矩形相等，则返回 1，否则返回 0。

- **MBRINTERSECTS(`geom1`, `geom2`)**
  如果 `geom1` 和 `geom2` 的最小边界矩形相交，则返回 1，否则返回 0。

- **MBROVERLAPS(`geom1`, `geom2`)**
  如果 `geom1` 和 `geom2` 的最小边界矩形重叠，则返回 1，否则返回 0。

- **MBRTOUCHES(`geom1`, `geom2`)**
  如果 `geom1` 和 `geom2` 的最小边界矩形相接，则返回 1，否则返回 0。

- **MBRWITHIN(`geom1`, `geom2`)**
  如果 `geom1` 的最小边界矩形在 `geom2` 的最小边界矩形之内，则返回 1，否则返回 0。

OpenGIS 规范定义了以下用于测试空间关系的函数。MySQL 目前以与相应的基于 MBR 的函数相同的方式实现它们。

- `CONTAINS(geom1, geom2)`
- `DISJOINT(geom1, geom2)`
- `EQUALS(geom1, geom2)`
- `INTERSECTS(geom1, geom2)`
- `OVERLAPS(geom1, geom2)`
- `TOUCHES(geom1, geom2)`
- `WITHIN(geom1, geom2)`

未实现的函数。OpenGIS 规范还定义了这些空间关系函数，但未实现：CROSSES()、DISTANCE() 和 RELATED()。

## C.2.10 XML 函数

本节中的函数允许使用 XPath 表达式处理表示 XML 片段的字符串，以从片段中提取文本或返回将匹配元素替换为另一字符串后的片段。

这些函数的 XML 字符串参数必须包含正确平衡和嵌套的标签。

这些函数使用 XPath 1.0。有关 XPath 的一般信息，请参阅 http://www.w3.org/TR/xpath 中的规范。XPath 支持存在一些限制。有关当前限制，请参阅 MySQL 参考手册。

- EXTRACTVALUE(xml_frag, xpath_expr)

将 XPath 表达式应用于评估 XML 字符串，并返回表达式匹配的元素的第一个文本节点的内容。如果表达式匹配多个元素，则结果是每个匹配元素的第一个文本节点用空格连接。

```
EXTRACTVALUE('<a><b>B</b></a>', '/a/b') -> 'B'
EXTRACTVALUE('<a><b>B</b><c>C</c></a>', '/a/b') -> 'B C'
```

如果没有匹配，则结果为空字符串（与匹配没有文本内容的元素相同）。

UPDATEXML() 在 MySQL 5.1.5 中引入。

- UPDATEXML(xml_str1, xpath_expr, xml_str2)

将 XPath 表达式应用于评估 XML 字符串，将匹配元素替换为 xml_new，并返回结果。如果表达式没有匹配或匹配多个元素，则 XML 字符串不做修改地返回。

UPDATEXML() 在 MySQL 5.1.5 中引入。

## C.2.11 杂项函数

本节中的函数不属于前面各节中的任何类别。

- BENCHMARK(n, expr)

重复 n 次评估表达式 expr。BENCHMARK() 是一个有些不同寻常的函数，旨在在 mysql 客户端程序中使用。其返回值始终为 0，因此无用。感兴趣的值是 mysql 在查询结果后显示的经过时间：

