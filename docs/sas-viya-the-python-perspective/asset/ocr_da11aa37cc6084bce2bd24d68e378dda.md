```
Out[22]:
[TableInfo]

Name      Rows      Columns Encoding \\
0 DATASOURCES.MEGACORP5M  70732833   46   utf-8

CreateTimeFormatted   ModTimeFormatted
JavaCharSet   CreateTime \\
0 01Mar2016:12:57:08 01Mar2016:12:57:08   UTF8 1.7724

ModTime   Global   Repeated   View   Sour
0 1.772456e+09   0   0   0   datasources/megacorp

SourceCaslib   Compressed
0 CASTestTmp   0
```

```
In [23]: %time mega.describe()
CPU times: user 261 ms, sys: 24 ms, total: 285 ms
Wall time: 12.1 s
Out[23]:
```

```
Date      DateByYear   DateByMonth \\
count  70732833.000000 70732833.000000 70732833.000000
mean   14389.447935   14209.155789   14374.679408
std    2653.775328    2651.783194    2653.766319
min    7305.000000    7305.000000    7305.000000
25%    12460.000000   12419.000000   12450.000000
50%    14605.000000   14245.000000   14579.000000
75%    16517.000000   16437.000000   16496.000000
max    18992.000000   18628.000000   18962.000000

...

StateLatitude  CityLongitude  CityLatitude
count  70732833.000000 70119950.000000 70119950.000000
mean   35.090183        -95.995716     34.365083
std    4.313599         12.363752      5.171787
min    31.051683        -122.418330    27.800283
25%    31.169358        -97.396111     30.694170
50%    32.615651        -92.289440     33.509170
75%    37.271892        -88.043060     37.775000
max    47.272951        -71.455280     47.606390
```