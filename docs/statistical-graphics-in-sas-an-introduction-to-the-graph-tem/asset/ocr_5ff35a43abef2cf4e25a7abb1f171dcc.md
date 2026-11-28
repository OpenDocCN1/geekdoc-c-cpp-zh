style sets this color as follows: `'gcfit' = cx003178`. The STATISTICAL style overrides the DEFAULT style definition and sets the color as follows: `'gcfit' = cx667FA2`. The MYCOLOR style overrides the STATISTICAL style definition and sets the color as follows: `'gcfit' = blue`. That is how the line becomes blue. The explanation for how the second fit line becomes red is analogous.

You could have gotten the same results with the following steps:

```
proc template;
   define style mycolor;
      parent = styles.statistical;
      class GraphFonts /
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt);
      class GraphFit / contrastcolor = blue;
      class GraphFit2 / contrastcolor = red;
   end;
run;

ods listing style=mycolor;
proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyColor Style';
   histogram weight;
   density weight / type=normal;
   density weight / type=kernel;
run;

footnote;
```

The results of these steps are not shown, but they exactly match Figure 3.6. In this case, the two versions of the MYCOLOR style are exactly equivalent. However, if the gcfit and gcfit2 colors had been used in more than one place, the two versions would not have been equivalent.

Part of the challenge of style modification is knowing what to change. The following step produces two linear regression fit lines, one for males and one for females:

```
ods listing style=mycolor;
proc sgplot data=sashelp.class;
   reg yweight x=height / datalabel=name group=sex;
run;

ods listing;
```

The results of this step are not shown, but they are not affected by this style change. Since the two fit functions come from a GROUP= option, it is the GraphData1 and GraphData2 style elements that control the appearance of the two groups, not the GraphFit and GraphFit2 style elements.

In this section, we have seen that the STATISTICAL style sets colors, but it does not change the style elements that use those colors. Rather, it relies on those style elements picking up the colors indirectly from the GraphColor style element. Similarly, the GraphFonts style element is defined in the STATISTICAL style, and it is used by the DEFAULT style in style elements such as the following:

```
class GraphTitleText /
   font = GraphFonts('GraphTitleFont')
   color = GraphColors('gtext');
```