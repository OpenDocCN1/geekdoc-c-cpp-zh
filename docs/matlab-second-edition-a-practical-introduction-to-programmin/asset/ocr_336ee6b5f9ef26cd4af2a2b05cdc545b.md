# QUICK QUESTION!

Could we produce the previous subplot using a loop?

**Answer:** Yes, we can store the names of the plots in a cell array. These names are put in the titles, and also concatenated with the string '(x,y)' and passed to the `eval` function to evaluate the function.

```
loopsubplot.m

% Demonstrates evaluating plot type names in order to
% use the plot functions and put the names in titles

year = 2007:2011;
pop = [0.9, 1.4, 1.7, 1.3, 1.8];
titles = {'bar', 'barh', 'area', 'stem'};
for i = 1:4
    subplot(2,2,i)
    eval(titles{i} '(year,pop)')
    title(titles{i})
    xlabel('Year')
    ylabel('Population')
end
```

For a matrix, the bar and barh functions will group together the values in each row. For example:

```
>> gropuages = [8 19 43 25; 35 44 30 45]
gropuages =
     8    19    43    25
    35    44    30    45
>> bar(gropuages)
>> xlabel('Group')
>> ylabel('Ages')
```

produces the plot shown in Figure 11.3.

Note that MATLAB groups together the values in the first row and then in the second row. It cycles through colors to distinguish the bars. The 'stack' option will stack rather than grouping the values, so the y value represented by the top of the bar is the sum of the values from that row (shown in Figure 11.4).

```
>> bar(gropuages,'stack')
>> xlabel('Group')
>> ylabel('Ages')
```

A histogram is a particular type of bar chart that shows the frequency of occurrence of values within a vector. Histograms use what are called bins to collect values that are in given ranges. MATLAB has a function to call a histogram, hist. Calling the function with the form hist(vec) by default takes the values in