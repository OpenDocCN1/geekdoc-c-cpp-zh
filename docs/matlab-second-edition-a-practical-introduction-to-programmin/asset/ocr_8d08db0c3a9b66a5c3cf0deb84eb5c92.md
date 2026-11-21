![](bbox=[0.335, 0.115, 0.865, 0.45])

# FIGURE 14.5 Random colors from a custom colormap

current colormap by passing the colormap matrix to the colormap function. Then, a 40 x 40 matrix of random integers in the range 1 to 3 (since there are just three colors) is created, and that is passed to the image function; the results are shown in Figure 14.5.

```
>> mycolormap = [0 0 0; 1 1 1; 1 0 0]
mycolormap =
     0     0     0
     1     1     1
     1     0     0
```

```
>> colormap(mycolormap)
>> mat = round(rand(40)*(3-1)+1);
>> image(mat)
```

The numbers in the colormap do not have to be integers; real numbers represent different shades as seen with the default colormap jet. For example, the following colormap gives us a way to visualize different shades of red as shown in Figure 14.6.

```
>> colors = [0 0 0; 0.2 0 0; 0.4 0 0; ...
0.6 0 0; 0.8 0 0; 1 0 0];
>> colormap(colors)
>> vec = 1:length(colors);
>> image(vec)
```