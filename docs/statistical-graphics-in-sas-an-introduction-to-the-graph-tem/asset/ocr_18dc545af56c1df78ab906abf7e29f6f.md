```
data sample(drop=i);
do i = 1 to 10000;
  a = normal (104) ;
  b = -0.25 * a + sqrt(1 - 0.25 ** 2) * normal (104) ;
  output;
end;
run;
```

```
data normal;
merge normal sample;
run;
```

```
proc sgrender data=normal template=contourplotparm;
run;
```

In this example, there are four variables that are plotted, X and Y (as in the previous example) and also A and B, which contain a random sample from the bivariate normal distribution. The plot displayed in Figure 1.90 has 'a' and 'b' (the scatter plot variable names) on the axes and has white space between the contours and the axes. However, the scatter plot itself is not displayed. While the GTL syntax used in this example is perfectly valid, it does not make the most desirable graph for several reasons that are discussed in the rest of this section. The graph that displays both the scatter plot and the contour plot is displayed in Figure 1.91 and is produced by the following steps:

```
proc template;
  define statgraph contourplotparm;
    mvar title;
    begingraph;
      entrytitle title;
      layout overlayequated / equatetype=square
        commonaxisopts=(viewmin=-4 viewmax=4)
        xaxisopts=(offsetmin=0 offsetmax=0)
        yaxisopts=(offsetmin=0 offsetmax=0);
        contourplotparm x=x y=y z=z / contourtype=gradient;
        scatterplot x=a y=b / markerattrs=(size=1px);
        contourplotparm x=x y=y z=z / contourtype=labelledline;
      endlayout;
    endgraph;
  end;
run;
```

```
data normal;
do x = -4 to 4 by 0.1;
do y = -4 to 4 by 0.1;
z = 0.164 * exp(-0.5 * ((x + y + 0.25) * x + (x * 0.25 + y) * y)) ;
output;
end;
end;
run;
```

```
data sample(drop=i);
do i = 1 to 10000;
a = normal (104) ;
b = -0.25 * a + sqrt(1 - 0.25 ** 2) * normal (104) ;
output;
end;
run;
```