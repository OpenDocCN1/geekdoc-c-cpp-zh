![](bbox=[0.1, 0.12, 0.43, 0.32])

![](bbox=[0.52, 0.12, 0.9, 0.36])

```
>> mat = randi(r,5)
     54   33   13   45   32
      2   46   44   25   58
     44   28   20   56   53
     25   20   35   55   42
     54   13   10   38   53
>> image(mat)
```

Of course, these “images” are rather crude; the elements representing the pixel colors are quite large blocks. A larger matrix would result in something more closely resembling an image, as shown in Figure 13.4.

```
>> mat = randi(r,500);
>> image(mat)
```

Although MATLAB has built-in colormaps, it is also possible to create others using any color combinations. For example, the following creates a customized colormap with just three colors: black, white, and red. This is then set to be the current colormap by passing the colormap matrix to the colormap function. Then, a 40 x 40 matrix of random integers in the range from 1 to 3 (as there are just three colors) is created, and that is passed to the image function; the results are shown in Figure 13.5.

```
>> mycolormap = [0 0 0; 1 1 1; 1 0 0]
mycolormap =
     0   0   0
     1   1   1
     1   0   0
>> colormap(mycolormap)
>> mat = randi(3,40);
>> image(mat)
```