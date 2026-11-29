userID - Identifier of the user (to perform data manipulation on user specific data)
minX, minY, maxX, maxY - bounding co-ordinates of land whose land type is to change
newLandType - Identifier of class of Land Type to which the land must be changed.

For example, a simple request for change of land use is encoded using KVP encoding

```
http://localhost/service?user=tester&minX=23.45&minY=24.34&maxX=45.67&maxY=67.8
OGC Complaint GET MAP Request
(Encoded using KVP Key-Value Pair and send using HTTP-GET)
http://localhost:8080/polyProject/switchUser?VERSION=1.1&REQUEST=GetMap&LAYERS=polygon&STYLES=None&SRS=&BBOX=418755.237974071,4569670.72466017,468691.884383251,4608998.2606327&WIDTH=786&HEIGHT=400&FORMAT=image/gif
```

This is mapped in GEO-ELCA according to the corresponding request to the web mapping server which is in ArcXML. GET_IMAGE Request sent to the web map server (in ArcXML) looks like what follows:

```
<?xml version="1.0"
encoding="UTF-8" ?>
<ARCXML version="1.1">
<REQUEST>
<GET_IMAGE>
<PROPERTIES>
<ENVELOPE minx="418755.237974071"
```

```
miny="4569670.72466017"
maxx="468691.884383251"
maxy="4608998.2606327" />
<IMAGESIZE
height="400" width="786" />
```

```
<LAYERS>
<LAYER
name="polygon" id="0" />
<LAYERS>
<LEGEND
title="Legend" font="Arial"
width="170" height="300"
autoextend="true" backgroundcol-
or="255,255,255" />
<PROPERTIES>
<LAYER type="acetate"
name="theNorthArrow">
<OBJECT
units="pixel">
<NORTHARROW
type="4" size="15" coords="20
35" shadow="32,32" angle="0"
antialiasing="True" />
</OBJECT>
</LAYER>
<LAYER type="acetate"
name="theScaleBar">
<OBJECT
units="pixel">
```

```
<SCALEBAR
screenlength="157" coords="471
3" mode="geodesic" fontcol-
or="0,0,0" fontstyle="Regular"
width="5" />
</OBJECT>
</LAYER>
</GET_IMAGE>
</REQUEST>
</ARCXML>
```