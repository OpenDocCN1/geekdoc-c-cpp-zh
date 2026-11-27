```
figure(2)
bar(x,y)
title('sqrt(x)')
```

18) Create a y vector which stores random integers in the 1 to 100 range. Create an x vector which iterates from 1 to the length of the y vector. Experiment with the plot function using different colors, line types, and plot symbols.

# Ch2Ex18.m

```
% Experiment with plot symbols and line types
y = randi([1, 100],1,15)
x = 1:length(y);
clf
plot (x,y,'rv')
figure(2)
plot (x,y,'g*:')
```

19) Plot sin(x) for x values ranging from 0 to pi (in separate Figure Windows):

+   - using 10 points in this range
+   - using 100 points in this range

# Ch2Ex19.m

```
% Plots sin(x) with 10 points and 100 points in range 0 to pi
x = linspace(0,pi,10);
y = sin(x);
clf
figure(1)
plot (x,y,'k*')
title('sin(x) with 10 points')
figure(2)
x = linspace(0,pi);
y = sin(x);
plot (x,y,'k*')
title('sin(x) with 100 points')
```

20) Atmospheric properties such as temperature, air density, and air pressure are important in aviation. Create a file that stores temperatures in degrees Kelvin at various altitudes. The altitudes are in the first column and the temperatures in the second. For example, it may look like this:

| 1000 | 288 |
| 2000 | 281 |
| 3000 | 269 |
| 5000 | 256 |
| 10000 | 223 |