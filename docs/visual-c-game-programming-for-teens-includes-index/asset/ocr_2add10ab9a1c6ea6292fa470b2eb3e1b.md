```
<portalx>0</portalx>
<portaly>0</portaly>
<portalfile />
</tiles>
.
.
.
<tiles>
<tile>16383</tile>
<value>158</value>
<data1 />
<data2 />
<data3 />
<data4 />
<collidable>false</collidable>
<portal>false</portal>
<portalx>0</portalx>
<portaly>0</portaly>
<portalfile />
</tiles>
</DocumentElement>
```

# Exporting the Level as a Bitmap

Also under the File menu is an option called Export Level Bitmap. This menu item will cause the entire tilemap to be saved as a single huge bitmap! This is a pretty interesting option that lets you see the whole game level as one huge image—suitable for framing, perhaps? I'm not sure if it's very useful in a game since it's so large, but there are some interesting uses for it (such as being used in a game manual or tutorial). The dimensions of the complete tilemap are 4096x4096 pixels, which is 65 MB of memory in an uncompressed bitmap! See Figure 6.4.

# Tile Property Viewing Options

The View menu, shown in Figure 6.5, can be used to toggle several options that affect what is shown in the editor window.

Figure 6.6 shows the default display in the editor window, in which both the Collidable and data1 field values are shown directly in the editor window. This is purely for the sake of convenience, and you may even want to modify the