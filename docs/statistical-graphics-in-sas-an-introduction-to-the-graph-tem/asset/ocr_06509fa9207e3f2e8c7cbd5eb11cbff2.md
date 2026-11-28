```
ods listing style=mycolor;
proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyColor Style';
   histogram weight;
   density weight / type=normal;
   density weight / type=kernel;
run;
ods listing;
footnote;
```

The results are displayed in Figure 3.5 and Figure 3.6.

PROC SGPLOT generates a template using the GTL for producing this graph. Two of the statements that it generates are as follows:

```
DensityPlot Weight / LineAttrs=GraphFit normal ()
   LegendLabel="Normal" NAME="DENSITY";
DensityPlot Weight / LineAttrs=GraphFit2 kernel()
   LegendLabel="Kernel" NAME="DENSITY1";
```

By default, PROC SGPLOT recognizes that the two DENSITY statements produce functions that need to be distinguished, and it uses the GraphFit and GraphFit2 style elements to set the line attributes.

There are no other graphical style elements defined in the STATISTICAL style. In particular, the style elements GraphFit and GraphFit2 are not defined. Their definitions and many others are in the parent DEFAULT style. It contains the following two statements:

```
class GraphFit /
   linethickness = 2px
   linestyle = 1
   markersize = 7px
   markersymbol = "circle"
   contrastcolor = GraphColors('gcfit')
   color = GraphColors('gcfit');
```

```
class GraphFit2 /
   linethickness = 2px
   linestyle = 4
   markersize = 7px
   markersymbol = "x"
   contrastcolor = GraphColors('gcfit2')
   color = GraphColors('gcfit2');
```

The first DENSITYPLOT statement specifies the option LINEATRS= and references the GraphFit style element. The DEFAULT style specifies the definition of the GraphFit style element, and it is not overridden by either the STATISTICAL style or the MYCOLOR style. The DEFAULT style sets the contrast color (the line color) for the fit line as follows: contrastcolor = GraphColors('gcfit'). The value of gcfit defined in GraphColors is used. The DEFAULT