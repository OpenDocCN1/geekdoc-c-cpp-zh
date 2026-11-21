```
>> [x,y,z] = sphere(15);
>> size(x)
ans =
   16   16
>> mesh(x,y,z)
>> title('Mesh of sphere')
```

Additionally, the colorbar function displays a color bar to the right of the plot, showing the range of colors.

Note: Options for colors will be described in Chapter 14.

```
>> [x,y,z] = sphere(15);
>> surf(x,y,z)
>> title('Surf of sphere')
>> colorbar
```

# 11.4 CUSTOMIZING PLOTS

There are many ways to customize figures in the Figure Window. Clicking on the Plot Tools icon will bring up the Property Editor and Plot Browser, with many options for modifying the current plot. Additionally, there are plot properties that can be modified from the defaults in the plot functions. Using the help facility with the function name will show all of the options for that particular plot function.

For example, the bar and barh functions by default put a “width” of 0.8 between bars. When called as bar(x,y), the width of 0.8 is used. If instead a third argument is passed, it is the width, for example, bar(x,y,width). The following script uses subplot to show variations on the width. A width of 0.6 results in more space between the bars. A width of 1 makes the bars touch each other, and with a width greater than 1, the bars actually overlap. The results are shown in Figure 11.14.

```
barwidths.m
% Subplot to show varying bar widths
year = 2007:2011;
pop = [0.9 1.4 1.7 1.3 1.8];

for i = 1:4
    subplot(1,4,i)
    % width will be 0.6, 0.8, 1, 1.2
    barh(year, pop, 0.4 + i*.2)
    title(sprintf('Width = %.1f',0.4 + i*.2))
    xlabel('Population')
    ylabel('Year')
end
```