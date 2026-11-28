# Figure 3.8 Markers and Lines Cycle with Different Periods in Groups

![](bbox=[0.185, 0.118, 0.773, 0.572])

When there is a group or classification variable, the colors, markers, and lines that distinguish the groups are derived from the GraphData\n elements that are defined with the style. In the DEFAULT\n style, these are elements GraphData1 through GraphData12. There can be any number of groups\neven though only twelve GraphData\n style elements are defined in the DEFAULT style. The\nfollowing steps create a data set with 40 groups, display one line per group, and produce Figure 3.8:

```
data x;
do y = 40 to 1 by -1;
   group = 'Group' || put (41 - y, 2. -L);
   do x = 0 to 10 by 5;
      if x = 10 then do; z = 11; l = group; end;
      else       do; z = .;  l = ' ' ; end;
      output;
   end;
end;
run;
```