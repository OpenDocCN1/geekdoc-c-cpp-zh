

```
>> mat = spiral(5)
mat =
     21   22   23   24   25
     20    7    8    9   10
     19    6    1    2   11
     18    5    4    3   12
     17   16   15   14   13
>> bar3(mat)
>> title('3D Spiral')
>> xlabel('x')
>> ylabel('y')
>> zlabel('z')
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_348_0.png)

Similarly, the pie3 function shows data from a vector as a 3D pie, as shown in Figure 11.11.

```
>> pie3([3 10 5 2])
```

Displaying the result of an animated plot in three dimensions is interesting. For example, try the following using the comet3 function:

```
>> t = 0:0.001:10*2*pi;
>> comet3(t.*cos(t), t.*sin(t), t)
```

Other interesting 3D plot types include mesh and surf. The mesh function draws a wireframe mesh of 3D points, whereas the surf function creates a surface plot by using color to display the parametric surfaces defined by the points. MATLAB has several functions that will create the matrices used for the (x,y,z) coordinates for specified shapes (e.g., sphere and cylinder).

For example, passing an integer n to the sphere function creates n+1 x n+1 x, y, and z matrices, which can then be passed to the mesh function (Figure 11.12) or the surf function (Figure 11.13).

```
>> [x,y,z] = sphere(15);
>> size(x)
ans =
     16   16
>> mesh(x,y,z)
>> title('Mesh of sphere')
```

Additionally, the colorbar function displays a colorbar to the right of the plot, showing the range of colors.

Note that more options for colors will be described in Chapter 13.

```
>> [x,y,z] = sphere(15);
>> surf(x,y,z)
>> title('Surf of sphere')
>> colorbar
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_349_0.png)

FIGURE 11.12 Mesh plot of sphere

The meshgrid function can be used to create (x,y) points for which z = f(x,y); then the x,y, and z matrices can be passed to mesh or surf. For example, the following creates a surface plot of the function cos(x) + sin(y), as seen in Figure 11.14.

```
>> [x, y] = meshgrid(-2*pi: 0.1: 2*pi);
>> z = cos(x) + sin(y);
>> surf(x,y,z)
>> title('cos(x) + sin(y)')
>> xlabel('x')
>> ylabel('y')
>> zlabel('z')
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_349_1.png)

FIGURE 11.13 Surf plot of sphere

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_350_0.png)

FIGURE 11.14 Use of meshgrid for f(x,y) points

## 11.4 CUSTOMIZING PLOTS

There are many ways to customize figures in the Figure Window. Clicking on the Plot Tools icon will bring up the Property Editor and Plot Browser, with many options for modifying the current plot. Additionally, there are plot properties that can be modified from the defaults in the plot functions. Using the help facility with the function name will show all of the options for that particular function.

For example, the bar and barh functions by default put a “width” of 0.8 between bars. When called as bar(x,y), the width of 0.8 is used. If, instead, a third argument is passed, it is width—for example, barh(x,y,width). The following script uses subplot to show variations on the width. A width of 0.6 results in more space between the bars. A width of 1 makes the bars touch each other, and with a width greater than 1, the bars actually overlap. The results are shown in Figure 11.15.

```
% Subplot to show varying bar widths.
year = 2013:2017;
pop = [0.9 1.4 1.7 1.3 1.8];
for i = 1:4
    subplot(1,4,i)
    % width will be 0.6, 0.8, 1, 1.2
    bar(year,pop,0.4+i*2)
    title(sprintf('Width = %i',0.4+i*2))
    xlabel('Population (mil)')
    ylabel('Year')
end
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_351_0.png)

FIGURE 11.15 Subplot demonstrates varying widths in a bar chart

## PRACTICE 11.3

Use help area to find out how to change the base level on an area chart (from the default of 0).

As another example of customizing plots, pieces of a pie chart can be “exploded” from the rest. In this case, two vectors are passed to the pie function: first the data vector, then a logical vector; the elements for which the logical vector is true will be exploded from (separated from) the pie chart. A third argument, a cell array of labels, can also be passed. The result is seen in Figure 11.16.

```
>> gradesnum = [11 14 8 3 1];
>> letgrades = {'A', 'B', 'C', 'D', 'F'};
>> which = gradesnum == max(gradesnum)
which =
     0   1   0   0   0
>> pie(gradesnum, which, letgrades)
>> title(strcat('Largest Fraction of Grades: ', ...
     letgrades(which)))
```

## 11.5 HANDLE GRAPHICS AND PLOT PROPERTIES

MATLAB uses what it calls Handle Graphics® in all of its figures. All figures consist of objects, each of which is assigned an object handle. The object handle is a unique real number that is used to refer to the object.

Objects include **graphics primitives** such as lines and text, as well as the axes used to orient the objects. The objects are organized hierarchically, and there are properties associated with each object. This is the basis of **object-oriented programming**: objects are organized hierarchically (e.g., a **parent** comes before its **children** in the hierarchy) and this hierarchy has ramifications in terms of the properties, generally children inherit properties from the parents.

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_352_0.png)

The hierarchy in MATLAB, as seen in the Help, “Organization of Graphics Objects,” can be summarized as follows:

| Figure | Parent |
| :--- | :--- |
| Axes | |
| Core Objects | Plot Objects | Children |

In other words, the Figure Window includes Axes, which are used to orient **Core objects** (primitives such as line, rectangle, text, and patch) and Plot Objects (which are used to produce the different plot types such as bar charts and area plots).

### 11.5.1 Plot Objects and Properties

The various plot functions return a handle for the plot object, which can then be stored in a variable. In the following, the plot function plots a sin function in a Figure Window (as shown in Figure 11.17) and returns a real number, which is the object handle. (Don’t try to make sense of the actual number used for the handle!) This handle will remain valid as long as the object exists.

```
>> x = -2*pi: 1/5 : 2*pi;
>> y = sin(x);
>> h1 = plot(x,y)
h1 =
   159.0142
>> xlabel('x')
>> ylabel('sin(x)')
```

> **Note**
> The Figure Window should not be closed, as that would make the object handle invalid as the object wouldn't exist anymore!

Object properties can be displayed using the get function and passing the handle of the plot object, as shown in the following. This shows properties such as the Color, LineStyle, LineWidth, and so on (and many you will not understand – don’t worry about it!).

```
>> get(h1)

   DisplayName: ''
   Annotation: [1x1 hg.Annotation]
       Color: [0 0 1]
    LineStyle: '-'
   LineWidth: 0.5000
      Marker: 'none'
   MarkerSize: 6
 MarkerEdgeColor: 'auto'
 MarkerFaceColor: 'none'
      XData: [1x3 double]
      YData: [1x3 double]
     ZData: [1x0 double]
  BeingDeleted: 'off'
   ButtonDownFcn: []
   Children: [0x1 double]
    Clipping: 'on'
   CreateFcn: []
   DeleteFcn: []
    BusyAction: 'queue'
  HandleVisibility: 'on'
       HitTest: 'on'
   Interruptible: 'on'
    Selected: 'off'
SelectionHighlight: 'on'
         Tag: ''
   Type: 'line'
 UIContextMenu: []
   UserData: []
    Visible: 'on'
     Parent: [185.0313]
   XDataMode: 'manual'
   XDataSource: ''
   YDataSource: ''
   ZDataSource: ''
```

By assigning the result of get to a variable, a structure is created in which the property names are the names of the fields. For example:

```
>> plotprop = get(h1);
>> plotprop.LineWidth
ans =
   0.5000
```

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_354_0.png)

FIGURE 11.17 Plot of sin function with default properties

A particular property can also be returned directly with get. For example, to determine the line width:

```
>> get(h1, 'LineWidth')
ans =
   0.5000
```

The objects, their MATLAB properties, what the properties mean, and valid values can be found in the MATLAB Help Documentation. Search for Lineseries Properties to see a list of the property names and a brief explanation of each.

For example, the Color property is a vector that stores the color of the line as three separate values for the Red, Green, and Blue intensities, in that order. Each value is in the range from 0 (which means none of that color) to 1. In the example above, the Color was [0 0 1], which means no red, no green, but full blue; in other words the line drawn for the sin function was blue. More examples of possible values for the Color vector include:

- [1 0 0] is red
- [0 1 0] is green
- [0 0 1] is blue
- [1 1 1] is white
- [0 0 0] is black
- [0.5 0.5 0.5] is a shade of gray

All of the properties listed by get can be changed, using the set function. The set function is called in the format:

```
set(objhandle, 'PropertyName', property value)
```

