You can modify the three-color ramp, which is used with gradient contours, surfaces, markers, and data labels with a continuous color response, by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class ThreeColorRamp /
         endcolor = GraphColors('gramp3cend')
         neutralcolor = GraphColors('gramp3cneutral')
         startcolor = GraphColors('gramp3cstart');
   end;
run;
```

You can modify the alternative three-color ramp, which is used with line contours, markers, and data labels with a segmented range color response, by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class ThreeColorAltRamp /
         endcolor = GraphColors('gconramp3cend')
         neutralcolor = GraphColors('gconramp3cneutral')
         startcolor = GraphColors('gconramp3cstart');
   end;
run;
```

You can modify the properties of outliers by modifying the following style definition:

```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphOutlier /
         linethickness = 2px
         linestyle = 42
         markersize = 7px
         markersymbol = "circle"
         contrastcolor = GraphColors('gcoutlier')
         color = GraphColors('goutlier');
   end;
run;
```