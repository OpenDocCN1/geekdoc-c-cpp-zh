As an example, a vector that stores a signal can contain both positive and negative values. (For simplicity, we will assume no zeros, however). For many applications it is useful to find the zero crossings, or where the signal goes from being positive to negative or vice versa. This can be accomplished using the functions sign, diff, and find.

```
>> vec = [0.2 -0.1 -0.2 -0.1 0.1 0.3 -0.2];
>> sv = sign(vec)
sv =
 1 -1 -1 -1 1 1 -1
>> dsv = diff(sv)
dsv =
 -2 0 0 2 0 -2
>> find(dsv ~= 0)
ans =
 1 4 6
```

This shows that the signal crossings are between elements 1 and 2, 4 and 5, and 6 and 7.

The meshgrid function can specify the x and y coordinates of points in images, or can be used to calculate functions on two variables x and y. It receives as input arguments two vectors, and returns as output arguments two matrices that specify separately x and y values. For example, the x and y coordinates of a 2 x 3 image would be specified by the coordinates:

```
(1,1) (2,1) (3,1)
(1,2) (2,2) (3,2)
```

The matrices that separately specify the coordinates are created by the meshgrid function, where x iterates from 1 to 3 and y iterates from 1 to 2:

```
>> [x y] = meshgrid(1:3,1:2)
x =
 1 2 3
 1 2 3
y =
 1 1 1
 2 2 2
```

As another example, let's say we want to evaluate a function f of two variables x and y:

```
f(x,y) = 2*x + y
```