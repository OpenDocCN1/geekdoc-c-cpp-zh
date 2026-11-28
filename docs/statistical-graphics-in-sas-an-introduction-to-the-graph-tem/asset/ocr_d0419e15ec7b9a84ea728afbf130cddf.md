If you like the STATISTICAL style, but prefer the fonts from the DEFAULT style, you can make a new style called MYSTYLE as follows:

```
```
proc template;
   define style mystyle;
      parent = styles.statistical;
      class GraphFonts
         "Fonts used in graph styles" /
         'GraphDataFont' = ("<sans-serif>, <MTsans-serif>",7pt)
         'GraphUnicodeFont' = ("<MTsans-serif>unicode>",9pt)
         'GraphValueFont' = ("<sans-serif>, <MTsans-serif>",9pt)
         'GraphLabelFont' = ("<sans-serif>, <MTsans-serif>",10pt,bold)
         'GraphFootnoteFont' = ("<sans-serif>, <MTsans-serif>",10pt)
         'GraphTitleFont' = ("<sans-serif>, <MTsans-serif>",11pt,bold)
         'GraphAnnoFont' = ("<sans-serif>, <MTsans-serif>",10pt);
   end;
run;
```
```

You can use the following steps to compare the three styles:

```
```
ods listing style=default;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'Default Style';
   reg y=weight x=height / datalabel=name;
run;
```
```

```
```
ods listing style=statistical;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'Statistical Style';
   reg y=weight x=height / datalabel=name;
run;
```
```

```
```
ods listing style=mystyle;

proc sgplot data=sashelp.class;
   title 'Class';
   footnote 'MyStyle Style';
   reg y=weight x=height / datalabel=name;
run;
```
```

```
```
ods listing;
```
```

The results are displayed in Figure 3.1, Figure 3.2, and Figure 3.3.