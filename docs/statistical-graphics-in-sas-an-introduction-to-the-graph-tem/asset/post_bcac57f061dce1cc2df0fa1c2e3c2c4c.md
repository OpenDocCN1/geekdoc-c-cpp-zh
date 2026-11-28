
### Figure 1.30 Outline, Fill, Transparency

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_0.png)

### Figure 1.31 Style Element Overrides

![](img/73fc1b1d55e23d32ddfff31af7aa2858_39_1.png)

The following steps create Figure 1.30:

```
proc template;
   define statgraph classfit3;
      begingraph;
      entrytitle 'Cubic Fit';
      layout overlay;
      modelband "cliband" / outlineattrs=GraphPredictionLimits
         display=(outline)
         datatransparency=0.5;
      modelband "clmband" / fillattrs=GraphConfidence
         datatransparency=0.5;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3
         clm="clmband" cli="cliband";
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=classfit3;
run;
```

Figure 1.30 has a style that is similar to the graph produced directly by PROC TRANSREG (shown in Figure 1.24) and to the graph produced directly by PROC SGPLOT (shown in Figure 1.25). The prediction limits are displayed as an outline without fill due to the DISPLAY=(OUTLINE) option. The style of the line is controlled by the OutlineAttrs=GraphPredictionLimits option, which uses the GraphPredictionLimits style element, which specifies a dashed line in this style. The DATATRANSPARENCY=0.5 option is specified so that the bands and outlines are 50% as transparent as the default. The confidence limits are displayed as a band without an outline due to the default setting of the DISPLAY= option, DISPLAY=(FILL). The style of the fill is controlled by the FillAttrs=GraphConfidence option, which uses the GraphConfidence style element.

The following steps create Figure 1.31:

```
proc template;
   define statgraph classfit4;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" /
               outlineattrs=GraphPredictionLimits (pattern=solid)
               display=(outline)
               datatransparency=0.5 ;
            modelband "clmband" /
               fillattrs=GraphConfidence (color=cx88AAAA)
               datatransparency=0.5 ;
            scatterplot y=weight x=height;
            regressionplot y=weight x=height / degree=3
               clm='clmband' cli='cliband';
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.class template=classfit4;
run;
```

These steps are similar to the preceding steps. However, one part of the GraphPredictionLimits style element is overridden, namely the line pattern. The option OutlineAttrs=GraphPredictionLimits (Pattern=Solid) creates prediction limits using all style elements from the GraphPredictionLimits element except for the default line style. Similarly, the FillAttrs=GraphConfidence (Color=cx88AAAA) option overrides the color of the GraphConfidence style element. All colors can be specified in values of the form CXrrggbb, where the last six characters specify RGB (red, green, blue) values on the hexadecimal scale of 00 to FF (or 0 to 255 base 10). HLS (hue/light/saturation) color specifications and all other color specifications available in SAS/GRAPH are also available in ODS Graphics.

### Figure 1.32 Inset Text with the GTL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_0.png)

### Figure 1.33 Special Characters with the GTL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_1.png)

### Figure 1.34 Special Characters with PROC SGPLOT

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_2.png)

### Figure 1.35 Alternative Syntax with the GTL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_41_3.png)

## 1.2.5 Text Insets and Special Characters

This section shows how to insert text into a graph including text with superscripts (R²) and a Greek letter with a special character (μ̂). The graph is the cubic fit function from the section “Regression Fit Plot” on page 6. The following step runs PROC TRANSREG with a cubic polynomial model and creates an ODS output data set with regression fit statistics including R square and the mean of the dependent variable:

```
proc transreg data=sashelp.class ss2;
   ods output fitstatistics=fs;
   model identity(weight) = spline(height) ;
run;
```

The following step stores the R square in a macro variable, R2, and the mean in a macro variable, Mean:

```
data _null_;
 set fs;
 if n_ = 1 then call symputx('R2', put(value2, 4.2), 'G');
 if n_ = 2 then call symputx('mean', put(value1, best6.), 'G');
 run;
```

The R square value is stored with a format of 4.2, and the mean is stored with the BEST6. format. Both are stored in the global macro symbol table. These values are inserted into plots as inset text entries in the next steps.

The following steps create a plot with the R square and the mean in the top left corner:

```
proc template;
 define statgraph classreg1;
  mvar r2 mean;
  begingraph;
   entrytitle 'Cubic Fit Function';
   layout overlay;
    entry halign=left 'R' {sup '2'} ' = ' r2
          ", Mean = " mean / valign=top;
    scatterplot y=weight x=height /
         regressionplot y=weight x=height / degree=3;
   endlayout;
  endgraph;
 end;
run;

proc sgrender data=sashelp.class template=classreg1;
run;
```

The MVAR statement specifies the two macro variables, R2 and Mean, so that they can be used in other parts of the template. The ENTRY statement in this example adds a single line of text to the top left of the plot consisting of an “R2”, an equal sign, the formatted R square value, a comma and spaces, “Mean =”, and the mean value. The inset text entry is created from a series of values on the ENTRY statement including constant text, special characters, and values retrieved from macro variables. The syntax ‘R’ {sup ‘2’} shows the syntax for superscripts. (Similarly, the syntax for subscripts is as follows: ‘x’ {sub ‘i’}.) Notice that the macro variables are specified without ampersands. Therefore, their values are not retrieved just before PROC TEMPLATE compiles the template; rather, the values are retrieved at the time that PROC SGRENDER is run. This approach enables you to create the template once and use it repeatedly for different analyses with different values for the two statistics. Also notice that the specification {sup ‘2’} does not appear in quotes. If it had appeared in quotes, then “{sup ‘2’}” would appear in the graph and not “2”. The results are displayed in Figure 1.32.

The following steps insert the same information into the plot, but with two differences:

```
proc template;
   define statgraph classreg2;
   mvar r2 mean;
   begingraph;
      entrytitle 'Cubic Fit Function';
      layout overlay /
         layout gridded / autoalign=(topleft topleft
                              bottomright bottomleft) ;
         entry 'R' (sup '2') ' = ' r2;
         entry " (*ESC*){unicode mu} (*ESC*){unicode hat} = " mean /
            textattrs=GraphValueText(family=GraphUnicodeText:FontFamily);
      endlayout;
      scatterplot y=weight x=height;
      regressionplot y=weight x=height / degree=3;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classreg2;
run;
```

The results of this step are displayed in Figure 1.33. In this example, the text is split onto two lines, and the mean is labeled by "$\hat{\mu}$" instead of "Mean". The LAYOUT GRIDDED statement groups the two ENTRY statements, which enables them to be moved and positioned as a group with one immediately following the other. You can place any number of ENTRY statements between the LAYOUT and the ENDLAYOUT statement. The LAYOUT GRIDDED statement has a number of options. For example, you can specify the options OPAQUE=TRUE, BORDER=TRUE, and BACKGROUNDCOLOR=style-reference | color to create an opaque box with a background and color. In this example, the AUTOALIGN= option is used to specify a list of preferred positions. ODS Graphics places the entries in the first position in the list available position. In this example, there are data in the top right, so the entries are placed in the top left.

The second ENTRY statement specifies "$\hat{\mu}$" with the specification (*ESC*){UNICODE mu} (*ESC*) {UNICODE hat} which appears in quotes. Special characters are specified as Unicode characters with an escape sequence. The (*ESC*) specification is a flag that indicates that a special character follows. When you use the (*ESC*) specification is discussed later on in this section. For now, simply note that the (sup '2') specification is not in quotes and is not escaped, whereas the Unicode specifications are in quotes and are escaped. The TEXTATTRS= option is specified so that a font that has the Unicode characters is used. Notice that the font is different for the two lines. Also notice that extra white space was added to slightly better align the parts of each line.

Greek letters are specified by: {UNICODE letter}. Lowercase Greek letters are specified by name (for example, ALPHA, BETA, GAMMA, ... OMEGA). Uppercase Greek letters are specified by appending an _U to the name (for example, ALPHA_U, BETA_U, GAMMA_U, ... OMEGA_U). Additional keywords include BAR, BAR2, HAT, TILDE, and PRIME. These Unicode values are part of the Unicode range called combining (nonspacing) diacritical marks. This means that they are drawn superimposed on the previous character rather than in the next position. These characters should always immediately follow the character to be over struck. Hence, {UNICODE MU}{UNICODE HAT} (which is correct), is different from {UNICODE HAT}{UNICODE MU} (which is backwards and incorrect), which is different from {UNICODE MU} {UNICODE HAT} (which includes a space and so is also incorrect).
