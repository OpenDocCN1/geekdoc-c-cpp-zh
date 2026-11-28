You can modify the grid lines by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphGridLines /
         displayopts = "auto"
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('ggrid')
         color = GraphColors('ggrid');
   end;
run;
```

The LAYOUT OVERLAY statement has the options: xAxisOpts=(GridDisplay=Auto_On) yAxisOpts=(GridDisplay=Auto_On). Other values for GRIDDISPLAY= include ON and OFF. If you really like grids, you can modify the style template by specifying displayopts = "on" to display grids everywhere except when GridDisplay=Off is specified in the graph template. If you are not fond of grids, then you can modify the style template by specifying displayopts = "off" to suppress grids everywhere except when GridDisplay=On is specified in the graph template. The line style for grids is style 1, which is a solid line. You could specify LineStyle = 2 for a dashed grid line. Many other line patterns are available.

You can modify outline properties for fill areas such as bars, box plots, ellipses, and histograms by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphOutlines /
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('goutlines')
         color = GraphColors('goutlines');
   end;
run;
```

You can modify border lines, such as the border around the graph wall and the legend border by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphBorderLines /
         linethickness = 1px
         linestyle = 1
         contrastcolor = GraphColors('gborderlines')
         color = GraphColors('gborderlines');
   end;
run;
```

You can eliminate the borders by setting LineThickness = 0px.