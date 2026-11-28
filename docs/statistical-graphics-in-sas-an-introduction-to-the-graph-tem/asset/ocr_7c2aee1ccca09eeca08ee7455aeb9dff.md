```
```sas
proc template;
   define statgraph matrix;
      begingraph / designheight=defaultdesignwidth;
         entrytitle 'Fisher Iris Data';
         layout gridded;
            scatterplotmatrix petallength petalwidth sepallength /
               ellipse=(type=mean) diagonal=(histogram normal kernel);
         endlayout;
      EndGraph;
   end;
run;
```
```

```
```sas
proc sgscatter data=iris(where=(species eq 3))
   template=matrix;
run;
```
```

```
```sas
proc sgscatter data=iris(where=(species eq 3));
   title 'Fisher Iris Data';
   matrix petallength petalwidth sepallength /
      ellipse=(type=mean) diagonal=(histogram normal kernel);
run;
```
```

The BEGINGRAPH statement has the option DESIGNHEIGHT=DEFAULTDESIGNWIDTH, which sets the height of the outer box that contains the graph to the default box width. The default design width is 640 pixels, and the default design height is 480 pixels. Hence, DESIGNHEIGHT=DEFAULTDESIGNWIDTH and DESIGNHEIGHT=640px are equivalent. The plot can actually be produced at any size, but by default it is designed at a size that is 480/640 = 3/4 as high as it is wide. The option DESIGNHEIGHT=DEFAULTDESIGNWIDTH is used to make a large square graph, designed for a size of 640 pixels by 640 pixels. Other common sizes in SAS/STAT templates include DESIGNWIDTH=DEFAULTDESIGNHEIGHT (a 480-pixel by 480-pixel square design) and DESIGNHEIGHT=360px (which works well for producing two side-by-side square plots).

All graph templates must contain a LAYOUT statement. Often, a LAYOUT OVERLAY statement or a LAYOUT LATTICE statement is used. However, this template uses a LAYOUT GRIDDED statement along with a SCATTERPLOTMATRIX statement. The SCATTERPLOTMATRIX statement, unlike all plotting statements discussed previously, cannot be specified in a LAYOUT OVERLAY block. The SCATTERPLOTMATRIX statement specifies the variables to be plotted. It also specifies options to produce a histogram on the diagonal along with normal and kernel density functions and a confidence ellipse for the means in the off diagonal plots. The results are displayed in Figure 2.1.

In the SG procedures, a scatter plot matrix is produced with PROC SGSCATTER and the MATRIX statement. Previous examples rely heavily on PROC SGPLOT. This is because previous examples produced single plots. You can use PROC SGSCATTER when you want to make a panel consisting of multiple plots. The remaining syntax is the same as the SCATTERPLOTMATRIX statement in the GTL. The results are displayed in Figure 2.2.