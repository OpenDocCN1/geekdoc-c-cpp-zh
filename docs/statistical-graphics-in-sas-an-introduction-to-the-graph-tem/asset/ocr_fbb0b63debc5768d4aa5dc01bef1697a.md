You can do many things to modify this template. You can change the titles, axis labels, colors, markers, and so on. All of these are illustrated in other parts of this book. You can switch the order of the layouts and put the variance-explained plot first; you can provide an overall title; and so on. However, rather than perform familiar or obvious changes, the rest of the book concentrates on understanding other aspects of the GTL and the complex templates that you might encounter.

# 4.7 Conditional Template Logic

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