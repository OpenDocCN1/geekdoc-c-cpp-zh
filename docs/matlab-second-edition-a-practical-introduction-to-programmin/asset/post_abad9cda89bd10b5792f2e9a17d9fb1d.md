
For an image that has \( m \times n \) pixels, the true color matrix would be a three-dimensional (3D) matrix with the size \( m \times n \times 3 \). The first two dimensions represent the coordinates of the pixel. The third index is the color component: \( (:,:,1) \) is the red, \( (:,:,2) \) is the green, and \( (:,:,3) \) is the blue.

The indexed representation instead would be an \( m \times n \) matrix of integers, each of which is an index into a colormap, which is size \( p \times 3 \) (where \( p \) is the number of colors available in that particular colormap). Each row in the colormap has three numbers representing one color: first the red, then the green, and then the blue component.

## 14.2.1 Colormaps

When an image is represented using a colormap, there are two matrices:

- The colormap matrix, which has dimensions \( p \times 3 \) where \( p \) is the number of available colors. Every row stores three real numbers in the range from 0 to 1, representing the red, green, and blue components of the color.

- The image matrix, with dimensions \( m \times n \). Every element is an index into the colormap, which means that it is an integer in the range 1 to \( p \).

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_441_0.png)

MATLAB has several built-in colormaps that are named; these can be seen and can be set using the built-in function colormap. The reference page on colormap displays them. Calling the function colormap without passing any arguments will return the current colormap, which by default is called jet.

The following stores the current colormap in a variable map, gets the size of the matrix (which will be the number of rows in this matrix, or in other words, the number of colors, by three columns), and displays the first five rows in this colormap. If the current colormap is the default jet, the following will be the result:

```
>> map = colormap;
>> [r c] = size(map)
r =
   64
c =
   3
>> map(1:5, :)
ans =
   0    0    0.5625
   0    0    0.6250
   0    0    0.6875
   0    0    0.7500
   0    0    0.8125
```

This shows that there are 64 rows, or in other words, 64 colors, in this particular colormap. It also shows that the first five colors are shades of blue.

The format for calling the image function is

```
image(mat)
```

where the matrix mat represents the colors in an m x n image (m x n pixels in the image). If the matrix has the size m x n, then each element is an index into the current colormap.

One way to display the colors in the jet colormap (which has 64 colors) is to create a matrix that stores the values 1 through 64, and pass that to the image function, as shown in Figure 14.2. When the matrix is passed to the image function, the value in each element in the matrix is used as an index into the colormap.

For example, the value in cmap(1,2) is 9, so the color displayed in location (1,2) in the image will be the color represented by the 9th row in the colormap. By using the numbers 1 through 64, we can see all colors in this colormap. The figure shows that the first colors are shades of blue, the last colors are shades of red, and in between are shades of aqua, green, yellow, and orange.

```
>> cmap = reshape(1:64, 8, 8)
cmap =
```

| 1 | 9 | 17 | 25 | 33 | 41 | 49 | 57 |
|---|---|---|---|---|---|---|---|
| 2 | 10 | 18 | 26 | 34 | 42 | 50 | 58 |
| 3 | 11 | 19 | 27 | 35 | 43 | 51 | 59 |
| 4 | 12 | 20 | 28 | 36 | 44 | 52 | 60 |
| 5 | 13 | 21 | 29 | 37 | 45 | 53 | 61 |
| 6 | 14 | 22 | 30 | 38 | 46 | 54 | 62 |
| 7 | 15 | 23 | 31 | 39 | 47 | 55 | 63 |
| 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 |

```
>> image(cmap)
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_443_0.png)

**FIGURE 14.2** Colormap display of the 64 colors in the jet colormap

Another example creates a 5 × 5 matrix of random integers in the range from 1 to the number of colors (stored in a variable r): the resulting image appears in Figure 14.3.

```
>> mat = round(rand(5) * (r - 1) + 1)
mat =
   54   33   13   45   32
    2   46   44   25   58
   44   28   20   56   53
   25   20   35   55   42
   54   13   10   38   53
```

```
>> image(mat)
```

Of course, these "images" are rather crude; the elements representing the pixel colors are quite large blocks. A larger matrix would result in something more closely resembling an image, as shown in Figure 14.4.

```
>> mat = round(rand(500) * (r - 1) + 1);
>> image(mat)
```

Although MATLAB has built-in colormaps, it is also possible to create others using any color combinations. For example, the following creates a customized colormap with just three colors: black, white, and red. This is then set to be the

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_444_0.png)

**FIGURE 14.3** A 5 x 5 display of random colors from the jet colormap

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_444_1.png)

**FIGURE 14.4** A 500 x 500 display of random colors

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_445_0.png)

**FIGURE 14.5** Random colors from a custom colormap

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

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_446_0.png)

**FIGURE 14.6** Shades of red

## PRACTICE 14.2

Given the following colormap, “draw” the scene shown in Figure 14.7. (Hint: Preallocate the image matrix. The fact that the first color in the colormap is white makes this easier.)

```
>> mycolors = [1 1 1; 0 1 0; 0 0 1; ...
0 0 1; 0 0 0.5; 0.3 0 0 ];
```

## 14.2.2 True color matrices

True color matrices are another way to represent images. True color matrices are 3D matrices. The first two coordinates are the coordinates of the pixel. The third index is the color component: (i, :, 1) is the red, (i, :, 2) is the green, and (i, :, 3) is the blue component. Each element in the matrix is of the type uint8, which is an unsigned integer type storing values in the range from 0 to 255. The minimum value, 0, represents the darkest hue available, so all 0s results in a black pixel. The maximum value, 255, represents the brightest hue. For example, if the values for given pixel coordinates px and py are: (px,py,1) is 255, (px,py,2) is 0, and (px,py,3) is 0, then pixel will be bright red. All 255s results in a white pixel. The image function displays the information in the 3D matrix as an image. For example, the following creates a 2 x 2 image as shown in Figure 14.8. The matrix is 2 x 2 x 3 where the third dimension is the color. The pixel in location (1,1) is red, the pixel in location (1,2) is blue, the pixel in location (2,1) is green, and the pixel in location (2,2) is black. It is necessary to cast the matrix to the type uint8.

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_446_1.png)

**FIGURE 14.7** Draw this tree with grass and sky

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_447_0.png)

**FIGURE 14.8** Image from a true color matrix

```
>> mat(1,1,1) = 255;
>> mat(1,1,2) = 0;
>> mat(1,1,3) = 0;
>> mat(1,2,1) = 0;
>> mat(1,2,2) = 0;
>> mat(1,2,3) = 255;
>> mat(2,1,1) = 0;
>> mat(2,1,2) = 255;
>> mat(2,1,3) = 0;
>> mat(2,2,1) = 0;
>> mat(2,2,2) = 0;
>> mat(2,2,3) = 0;
>> mat = uint8(mat);
>> image(mat)
```

The function imread can read in an image file, for example, a JPEG (.jpg) file. The function reads color images into a 3D matrix.

```
>> myimage = imread('Fishing_1.JPG');
>> size(myimage)
ans =
  1536   2048    3
```

In this case, the image is represented as a true color matrix. This indicates that the image has 1536 x 2048 pixels. The image function displays the information in this 3D matrix as an image, as shown in Figure 14.9.

```
>> image(myimage)
```
