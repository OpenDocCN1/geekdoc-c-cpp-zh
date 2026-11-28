
![](img/73fc1b1d55e23d32ddfff31af7aa2858_130_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_130_1.png)

The following steps create a scatter plot of the iris data for each of the three species:

```
proc template;
   define statgraph panel;
      begingraph / designheight=defaultdesignwidth;
      layout datapanel classvars=(species) / rows=2 columns=2
         rowdatarange=union columndatarange=union;
      layout prototype;
         scatterplot x=petallength y=petalwidth;
      endlayout;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgpanel data=sashelp.iris;
   title 'Fisher Iris Data';
   panelby species;
   scatter x=petallength y=petalwidth;
run;
```

```
proc sgrender data=sashelp.iris template=panel;
run;
```

The results are displayed in Figure 2.25 and Figure 2.26. In the template, the options RowDataRange=union ColumnDataRange=union are specified to enable ODS Graphics to create separate axis scales for each row and each column. The option in the PANELBY statement that controls row and column axis scaling is the UNISCALE= option, and it is not used in this example. The differences between Figure 2.25 and Figure 2.26 are due to the specification of the scaling options.

You should also note that as of SAS 9.2, computed plot statements (for example, BOXPLOT, DENSITYPLOT, ELLIPSE, HISTOGRAM, LOESSPLOT, MODELBAND, PBSPLINEPLOT, and REGRESSIONPLOT) cannot be used inside of the LAYOUT PROTOTYPE block which is inside the LAYOUT DATAPANEL and the LAYOUT DATALATTICE blocks. This might change in a future SAS release. The equivalent statements are, however, allowed with PROC SGPANEL.

## Chapter 3

## Style Templates

| 3.1 | ODS Styles | 116 |
| --- | --- | --- |
| 3.2 | ODS Style Modification | 126 |
| 3.3 | Colors and Groups | 140 |
| 3.4 | An All-Color Style | 145 |
| 3.5 | An Ad Hoc Style Modification for Groups | 146 |
| 3.6 | Color Changes in a Survival Plot | 148 |
| 3.7 | Direct Style Modifications | 149 |
| 3.8 | References | 152 |

ODS styles control the colors and general appearance of all graphs and tables. Styles are composed of style elements that control specific aspects of graphs (for example, the font of a title, the color of a reference line, the style of a regression fit line, and so on). Graphs are constructed from three sources: a data object (in the case of an analytical procedure) or a SAS data set (in the case of PROC SGRENDER or an SG procedure), a graph template, and a style template. The following steps create a scatterplot from a graph template called ClassScatter, a style called STATISTICAL (which has a style template called Styles.Statistical), and a SAS data set called Sashelp.Class:

```
proc template;
   define statgraph classscatter;
      begingraph;
         entrytitle 'Weight By Height';
         layout overlay;
            scatterplot y=weight x=height / markerattrs=GraphData2;
         endlayout;
      endgraph;
   end;
run;

ods listing style=statistical;
proc sgrender data=sashelp.class template=classscatter;
run;
```

The results are not displayed, but the appearance of the markers in the scatterplot is controlled by the GraphData2 style element in the STATISTICAL style.

This chapter describes the components of styles and some of the differences between them. The section “ODS Styles” on page 116 explains some of the basics of styles and style templates. The section “ODS Style Modification” on page 126 shows PROC TEMPLATE steps that you can use to modify individual style elements. The section “Colors and Groups” on page 140 explains colors, the GraphData style elements, and how styles are used to control the display of groups of observations (for example, with data grouped by sex or other categorical variables). The section “An All-Color Style” on page 145 explains how to construct a style where groups are only distinguished by color (and not by marker or line differences). The section “Color Changes in a Survival Plot” on page 148 demonstrates how to modify colors in the Kaplan-Meier survival plot. The section “Direct Style Modifications” on page 149 explains more about colors and provides additional examples of style modification.

### 3.1 ODS Styles

The definition of a style is provided by a style template. The following step lists the names of all style templates:

```
proc template;
list styles;
run;
```

The results of this step are not displayed, but a few of the style templates in the list include: Styles.Analysis, Styles.Default, Styles.Journal, Styles.Journal2, Styles.Listing, Styles.Rtf, and Styles.Statistical. These templates define the styles that are most often used for statistical work. The STATISTICAL style is used by default in SAS/STAT documentation and in this book.

The following step displays the STATISTICAL style template:

```
proc template;
source styles.statistical;
run;
```

The first two lines of the results are as follows:

```
define style Styles.Statistical;
parent = styles.default;
```

The parent for the STATISTICAL style is the DEFAULT style, so the STATISTICAL style inherits many of its properties from the DEFAULT style. The following step displays the DEFAULT style:

```
proc template;
source styles.default;
run;
```

The results do not contain a PARENT= option, so the STATISTICAL style has only one parent, namely the DEFAULT style. The STATISTICAL style is defined first by the DEFAULT style, but some aspects of the DEFAULT style are overridden. The first part of the STATISTICAL style that pertains to graphics is the following declaration of fonts:

```
style Graph Fonts /
   'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
   'GraphUnicodeFont' = ("<MTsans-serif-unicode>",9pt)
   'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
   'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt)
   'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt,italic)
   'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
   'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
```

Its counterpart in the DEFAULT style is as follows:

```
class Graph Fonts
   "Fonts used in graph styles" /
   'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
   'GraphUnicodeFont' = ("<MTsans-serif-unicode>",9pt)
   'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
   'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold)
   'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt)
   'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
   'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
```

GraphDataFont is used for point and line labels, GraphUnicodeFont is used for special symbols, GraphValueFont is used for tick and legend labels, GraphLabelFont is used for axis labels, GraphFootnoteFont is used for footnotes, GraphTitleFont is used for titles, and GraphAnnoFont is used for annotations. Axis labels are bold in the DEFAULT style, whereas axis labels are not bold in the STATISTICAL style. Footnotes are italic in the DEFAULT style, whereas footnotes are not italic in the STATISTICAL style. Both styles use a bold font for the title, and that font is larger than the other fonts.

It is instructive to see the fonts that are used for tables and other nongraphical output in the RTF style as well, since that style element shows additional font specifications. The fonts style element in the RTF style is as follows:

```
style Fonts /
   'TitleFont2' = ("<serif>, Times Roman",12pt,bold italic)
   'TitleFont' = ("<serif>, Times Roman",13pt,bold italic)
   'StrongFont' = ("<serif>, Times Roman",10pt,bold)
   'EmphasisFont' = ("<serif>, Times Roman",10pt,italic)
   'FixedEmphasisFont' = ("<monospace>, Courier",9pt,italic)
   'FixedStrongFont' = ("<monospace>, Courier",9pt,bold)
   'FixedHeadingEmphasisFont' = ("<monospace>, Courier",9pt,bold)
   'BatchFixedFont' = ("SAS Monospace, <monospace>, Courier", 6.7pt)
   'FixedFixed' = ("<monospace>, Courier",9pt)
   'headingEmphasisFont' = ("<serif>, Times Roman",11pt,bold italic)
   'headingFont' = ("<serif>, Times Roman",11pt,bold)
   'docFont' = ("<serif>, Times Roman",10pt);
```
