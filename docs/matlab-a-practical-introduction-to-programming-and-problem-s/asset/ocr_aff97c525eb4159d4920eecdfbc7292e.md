again animates the sin function. The axis function is used so that MATLAB will use the same set of axes for all frames, and using the min and max functions on the data vectors x and y will allow us to see all points. It displays the “movie” once in the for loop, and then again when the movie function is called.

```
sinmovie.m
% Shows a movie of the sin function
clear
x = -2*pi: 1/5 : 2*pi;
y = sin(x);
n = length(x);
for i = 1:n
    plot(x(i), y(i), '*r* ')
    axis([min(x)-1 max(x)+1 min(y)-1 max(y)+1])
    M(i) = getframe;
end
movie(M)
```

# 11.3 THREE-DIMENSIONAL PLOTS

MATLAB has functions that will display 3D plots. Many of these functions have the same name as the corresponding 2D plot function with a “3” at the end. For example, the 3D line plot function is called plot3. Other functions include bar3, bar3h, pie3, comet3, and stem3.

Vectors representing x, y, and z coordinates are passed to the plot3 and stem3 functions. These functions show the points in 3D space. Clicking on the rotate 3D icon and then in the plot allows the user to rotate to see the plot from different angles. Also, using the grid function makes it easier to visualize, as shown in Figure 11.8.

```
>> x = 1:5;
>> y = [0 -2 4 11 3];
>> z = 2:2:10;
>> plot3(x,y,z, '*k*')
>> grid
>> xlabel('*x*')
>> ylabel('*y*')
>> zlabel('*z*')
>> title('3D Plot')
```

For the bar3 and bar3h functions, y and z vectors are passed and the function shows 3D bars as shown, for example, for bar3 in Figure 11.9.