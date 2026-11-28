```
proc template;
   define statgraph block;
      begingraph;
         entrytitle 'Annual Cycle of Pressure Differences';
         layout overlay;
            blockplot x=month block=year / valuealign=bottom
               datatransparency=0.75 display=(fill values);
            scatterplot y=pressure x=month;
            pbsplineplot y=pressure x=month;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=enso template=block;
run;
```

The results are displayed in Figure 1.92. The ENSO data set contains a variable, Year, that contains integer values in the range 1 to 14. The block plot displays each year using a color that is distinguishable from the other colors in the vicinity (although colors can eventually repeat). The X axis variable is month, which is the same as in the scatter plot and penalized B-spline plot. The values of the Year variable are displayed since the DISPLAY= option specifies VALUES. They are displayed at the bottom of the graph since the option VALUEALIGN=BOTTOM is specified. By default, the standard display is unoutlined filled bands without labels. The locations where the values are displayed are controlled by the options VALUEHALIGN=LEFT | CENTER | RIGHT | START and VALUEALIGN=TOP | CENTER | BOTTOM.

The following steps create a fit plot overlaid on a block plot of the 42-month El Niño cycle, which is displayed in Figure 1.93:

```
proc template;
   define statgraph block2;
      begingraph;
         entrytitle 'El Ni (*ESC*){unicode "00F1"x}o '
            'Cycle of Pressure Differences';
         layout overlay / axisopts=(offsetmin=0 offsetmax=0);
            blockplot x=month block=elnino /
               datatransparency=0.75 display=(fill outline);
            scatterplot y=pressure x=month;
            pbsplineplot y=pressure x=month;
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=enso template=block2;
run;
```