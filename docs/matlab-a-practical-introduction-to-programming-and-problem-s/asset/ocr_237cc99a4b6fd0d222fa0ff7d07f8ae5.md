# 11.1.1 Matrix of plots

Another function that is very useful with all types of plots is subplot, which creates a matrix of plots in the current Figure Window. Three arguments are passed to it in the form subplot(r,c,n); where r and c are the dimensions of the matrix and n is the number of the particular plot within this matrix. The plots are numbered rowwise starting in the upper left corner. In many cases, it is useful to create a subplot in a for loop so the loop variable can iterate through the integers 1 through n.

When the subplot function is called in a loop, the first two arguments will always be the same since they give the dimensions of the matrix. The third argument will iterate through the numbers assigned to the elements of the matrix. When the subplot function is called, it makes the specified element the “active” plot; then, any plot function can be used complete with formatting such as axis labeling and titles within the element.

For example, the following subplot shows the difference, in one Figure Window, between using 10 points and 20 points to plot sin(x) between 0 and 2 * pi. The subplot function creates a 1 x 2 row vector of plots in the Figure Window, so that the two plots are shown side by side. The loop variable i iterates through the values 1 and then 2.

The first time through the loop, when i has the value 1, 10 * 1 or 10 points are used, and the value of the third argument to the subplot function is 1. The second time through the loop, 20 points are used and the third argument to subplot is 2. Note that sprintf is used to print how many points were used in the subplot titles. The resulting Figure Window with both plots is shown in Figure 11.1.1.

subplotex.m

```
% Demonstrates subplot using a for loop
for i = 1:2
    x = linspace(0,2*pi,10 * i);
    y = sin(x);
    subplot(1,2,i)
    plot(x,y,'ko')
    xlabel('x')
    ylabel('sin(x)')
    title(sprintf('%d Points',10 * i))
end
```

# QUICK QUESTION!

What are some options for plotting more than one graph? Answer: There are several methods, depending on whether you want them in a single Figure Window superimposed (using hold on), in a matrix in a single Figure Window (using subplot), or in multiple Figure Windows (using figure(n)).