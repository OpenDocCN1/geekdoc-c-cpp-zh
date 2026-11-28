
graph. Each individual LAYOUT OVERLAY block is designed in much the same way it would be designed if it were in a one-panel display. However, in practice it is not unusual for an “unpacked graph” (a graph produced in a single panel) to be different from the same graph packed into a display with other graphs.

### Figure 4.17 Panel with Two Graphs

![](img/73fc1b1d55e23d32ddfff31af7aa2858_192_0.png)

In some cases, the unpacked plot might have additional graph elements due to the increased room in the unpacked plot. One difference in the paneled plot is the title. In this case, the goal is to have two titles, one for each plot with no overall title. Hence, there is no ENTRYTITLE statement. Instead, there are two ENTRY statements, which place the title outside (and above) each plot by using the GraphLabelText style element. By default, without this style specification, the text would be smaller and would not look like other titles. The LOCATION=OUTSIDE option is an example of one of the undocumented options that are specified in some templates.

The last SERIESPLOT statement specifies the lineattrs=GraphDataDefault (pattern=dot) option. The properties of the line produced by this statement are controlled by the GraphDataDefault style element. However, one aspect of the style (namely the line pattern) is overridden and a dotted line is used instead. PATTERN= is one of the options in the LINEATTRS= option, rather than the name of a style element (which is MarkerSymbol). Since GraphDataDefault is the default style for the first series plot in the second overlay layout, the specification in the second series plot ensures that the two series have identical styles (except for one aspect) so that they can be distinguished in the legend. Most SAS/STAT templates do not hardcode graph elements such as this (the dotted line); usually they strictly use style elements. However, on occasion you will see explicit specifications. For example, the LOESS and TRANSREG procedures use the specification MarkerAttrs=GraphData1 (symbol=star size=15) to mark the minimum of a function that is being optimized. This specification produces a large star. Numerical sizes like SIZE=15 are design sizes; they can be stretched or shrunk to other sizes while preserving the aspect ratio.

You can do many things to modify this template. You can change the titles, axis labels, colors, markers, and so on. All of these are illustrated in other parts of this book. You can switch the order of the layouts and put the variance-explained plot first; you can provide an overall title; and so on. However, rather than perform familiar or obvious changes, the rest of the book concentrates on understanding other aspects of the GTL and the complex templates that you might encounter.

## 4.7 Conditional Template Logic

This example explains the layout of a template with conditional logic and nested IF statements. You might need to understand conditional template logic when you determine which part of a template to modify. The survival estimate plot from the LIFETEST procedure has a long and complicated template, which includes nested IF statements. We assume at this point that you know how to run the procedure and find the name of the template. A very small part of the template is as follows:

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
  dynamic . . ;
BeginGraph;
  if (NSTRATA=1)
    if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate " " for " STRATUMID;
    else
      entrytitle "Product-Limit Survival Estimate";
    endif;
  if (PLOTATRISK)
    entrytitle "with Number of Subjects at Risk" / textattrs=
      GRAPHVALUETEXT;
  endif;
  layout overlay . . ;
    . . ;
  endlayout;
  else
    entrytitle "Product-Limit Survival Estimates";
    if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
    endif;
    layout overlay . . ;
      . . ;
    endlayout;
  endif;
EndGraph;
end;
```

This layout is confusing even when displayed like this with most details removed. In its original form at 145 lines, it is even more confusing. To understand the layout of this template, you must carefully evaluate the IF, ELSE, ENDIF, structure. The following step shows the structure manually re-indented, with additional details removed and additional white space added:

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID)) entrytitle . . ;
      else entrytitle . . ;
      endif;

      if (PLOTATRISK) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   else

      entrytitle . . ;

      if (EXISTS(SECONDTITLE)) entrytitle . . ;
      endif;

      layout overlay . . .;
         . . .
      endlayout;

   endif;
   EndGraph;
end;
```

The IF and ELSE statements do not perform as do the similarly named statements in the DATA step. There are no DO and END statements. When the first IF condition is true, the statements under the first IF statement are executed until control reaches the ELSE statement at the same indentation level. The statements in the ELSE block include everything below the ELSE and through the ENDIF statement at the same level. Inside the first IF block, a title is provided if a condition is true. Otherwise a different title is provided, and that block ends with the first ENDIF statement.

If there is one stratum (NSTRATA=1), then the graph consists of one of two conditional titles followed by a conditional second title followed by a graph defined in a layout. With more than one stratum, the graph consists of an unconditional title, a conditional second title, and a graph defined in a different layout. Sometimes the easiest way to understand a template structure is to do precisely what is done here: copy the template and remove details until you are left with an outline of the overall structure. Then use that knowledge to go back and evaluate and modify the full template.

The following provides a similar manual re-edit and pruning, this time concentrating on the titles:

```
define statgraph Stat.Lifetest.Graphics.ProductLimitSurvival;
   dynamic . . ;
   BeginGraph;
   if (NSTRATA=1)
      if (EXISTS(STRATUMID))
      entrytitle "Product-Limit Survival Estimate" " for " STRATUMID;
      else
      entrytitle "Product-Limit Survival Estimate";
      endif;
   if (PLOTATRISK)
      entrytitle "with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   else
      entrytitle "Product-Limit Survival Estimates";
      if (EXISTS(SECONDTITLE))
      entrytitle SECONDTITLE / textattrs=GRAPHVALUETEXT;
      endif;
   .
   .
   endif;
   EndGraph;
end;
```

You can see that titles can come from literal strings, dynamic variables, or both. If you are unclear about which title appears in the output, you can temporarily show how the titles by adding some text to clearly show which is which. The following statements show how:

```
entrytitle "(1) Product-Limit Survival Estimate" " for " STRATUMID;
entrytitle "(2) Product-Limit Survival Estimate";
entrytitle "(3) with Number of Subjects at Risk" / textattrs=GRAPHVALUETEXT;
entrytitle "(4) Product-Limit Survival Estimates";
entrytitle "(5) " SECONDTITLE / textattrs=GRAPHVALUETEXT;
```

If you submit the full template with titles like these, you can clearly see whether a title is used and where it is used. You can apply the same technique to axis labels, legend labels, and any other text in the template. Then you can remove the identification numbers, modify the text of interest, and submit the modified template. For example, you might wish to change the first, second, and fourth title to "Kaplan-Meier Plot". Note that it is not always sufficient to find and change the first entry title in a template.

In a previous example, an ENTRY statement specified the style element GraphLabelText so that the entry text would look like a title. In this template, an ENTRYTITLE statement specifies the style element GraphValueText so that second titles are subordinate (less bold or smaller according to the style) to the first title lines.
