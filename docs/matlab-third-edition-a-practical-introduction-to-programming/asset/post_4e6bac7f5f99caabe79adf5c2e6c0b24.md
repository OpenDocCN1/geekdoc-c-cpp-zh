
This method is the most efficient.

Another method would be to create structure variables first for the points, and then use these for the fields in the struct function (instead of using another struct function).

```
>> pointone = struct('x', 5, 'y', 11);
>> pointtwo = struct('x', 7, 'y', 9);
>> lineseg = struct('endpoint1', pointone,...
'endpoint2', pointtwo);
```

A third method, the least efficient, would be to build the nested structure one field at a time. As this is a nested structure with one structure inside of another, the dot operator must be used twice here to get to the actual x and y coordinates.

```
>> lineseg.endpoint1.x = 2;
>> lineseg.endpoint1.y = 4;
>> lineseg.endpoint2.x = 1;
>> lineseg.endpoint2.y = 6;
```

Once the nested structure has been created, we can refer to different parts of the variable lineseg. Just typing the name of the variable shows only that it is a structure consisting of two fields, endpoint1 and endpoint2, each of which is a structure.

```
>> lineseg
lineseg =
endpoint1: [1x1 struct]
endpoint2: [1x1 struct]
```

Typing the name of one of the nested structures will display the field names and values within that structure:

```
>> lineseg.endpoint1
ans =
x: 2
y: 4
```

Using the dot operator twice will refer to an individual coordinate, such as in the following example:

```
>> lineseg.endpoint1.x
ans =
2
```

## QUICK QUESTION!

How could we write a function strpoint that return a string '(x,y)' containing the x and y coordinates? For example, it might be called separately to create strings for the two endpoints and then printed as shown here:

```
>> fprintf('The line segment consists of %s and %s\n'...
 strpoint(lineseg.endpoint1), ...
 strpoint(lineseg.endpoint2))
```

The line segment consists of (2, 4) and (1, 6)

## Answer

As an end of structure is passed to an input argument in the function, the dot operator is used within the function to refer to the x and y coordinates. The sprintf function is used to create the string that is returned.

```
function ptstr = strpoint(ptstruct)
% strpoint receives a struct containing x and y
% coordinates and returns a string '(x,y)'
% format: strpoint(structure with x and y fields)
ptstr = sprintf('(%d, %d)', ptstruct.x, ptstruct.y);
end
```

## 8.2.6 Vectors of Nested Structures

Combining vectors and nested structures, it is possible to have a vector of structures in which some fields are structures themselves. Here is an example in which a company manufactures cylinders from different materials for industrial use. Information on them is stored in a data structure in a program. The variable cyls is a vector of structures, each of which has fields code, dimensions, and weight. The dimensions field is a structure itself consisting of fields rad and height for the radius and height of each cylinder.

| code | cyls | dimensions | | weight |
| :---: | :---: | :---: | :---: | :---: |
| | | rad | height | |
| 1 | x | 3 | 6 | 7 |
| 2 | a | 4 | 2 | 5 |
| 3 | c | 3 | 6 | 9 |

The following is an example of initializing the data structure by preallocating:

```
>> clys(3) = struct('code', 'c', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 9);
>> clys(1) = struct('code', 'x', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 7);
>> clys(2) = struct('code', 'a', 'dimensions', ...
struct('rad', 4, 'height', 2), 'weight', 5);
```

There are several layers in this variable. For example:

- clys is the entire data structure, which is a vector of structs
- clys(1) is an individual element from the vector, which is a struct
- clys(2).code is the code field from the struct clys(2); it is a character
- clys(3).dimensions is the dimensions field from the struct clys(3); it is a struct itself
- clys(1).dimensions.rad is the rad field from the struct clys(1).dimensions; it is a double number.

For these cylinders, one desired calculation may be the volume of each cylinder, which is defined as \(\pi * r^2 * h\), where r is the radius and h is the height. The following function printcylvols prints the volume of each cylinder, along with its code for identification purposes. It calls a subfunction to calculate each volume.

```
printcylvols.m
function printcylvols(clys)
% printcylvols prints the volumes of each cylinder
% in a specialized structure
% Format: printcylvols(cylinder structure)
% It calls a subfunction to calculate each volume

for i = 1:length(clys)
    vol = cylvol(clys(i).dimensions);
    fprintf('Cylinder %c has a volume of %.1f in^3\n', ...
    clys(i).code, vol);
end
end

function cvol = cylvol(dims)
% cylvol calculates the volume of a cylinder
% Format: cylvol(dimensions struct w/ fields 'rad', 'height')
cvol = pi * dims.rad ^ 2 * dims.height;
end
```

The following is an example of calling this function.

```
>> printcylvols(clys)
Cylinder x has a volume of 169.6 in^3
Cylinder a has a volume of 100.5 in^3
Cylinder c has a volume of 169.6 in^3
```

Note that the entire data structure, cyls, is passed to the function. The function loops through every element, each of which is a structure. It prints the code field for each, which is given by cyls(i).code. To calculate the volume of each cylinder, only the radius and height are needed, so rather than passing the entire structure to the subfunction cylvol (which would be cyls(i)), only the dimensions field is passed (cyls(i).dimensions). The function then receives the dimensions structure as an input argument, and uses the dot operator to refer to the rad and height fields within it.

## PRACTICE 8.5

Modify the function cylvol to calculate the surface area of the cylinder in addition to the volume (2 pi r^2 + 2 pi r h).

## Explore Other Interesting Features

- Explore the built-in functions cell2struct, which converts a cell array into a vector of structs, and struct2cell, which converts a struct to a cell array.

- Find the functions that convert from cell arrays to number arrays and vice versa.

- Explore the orderfields function.

- Cell arrays and vectors of structures are the main data structures that are typically used in MATLAB. However, MATLAB supports object-oriented programming; as a result, it has built-in classes and allows you to create your own classes. Using classes, you can create other types of data structures (such as linked lists). Some of the terminology and ideas (including objects, handles, and call-back functions) will be introduced in later chapters in this book in the context of more sophisticated plotting techniques and programming graphical user interfaces. For example, there is a class in MATLAB named Map. Using it, you can create your own Map objects, which essentially give you an alternate way of indexing into an array (e.g., you can use strings instead of indices 1,2,3, etc.).

- Explore the functions deal (which assigns values to variables) and orderfields, which puts structure fields in alphabetical order.

## Summary

## Common Pitfalls

- Confusing the use of parentheses (cell indexing) versus curly braces (content indexing) for a cell array.

- Forgetting to index into a vector using parentheses or referring to a field of a structure using the dot operator.

## Programming Style Guidelines

- Use arrays when values are the same type and represent in some sense the same thing.

- Use cell arrays or structures when the values are logically related, but not the same type or the same thing.

- Use cell arrays, rather than character matrices, when storing strings of different lengths.

- Use cell arrays, rather than structures, when it is desired to loop through the values or to vectorize the code.

- Use structures, rather than cell arrays, when it is desired to use names for the different values rather than indices.

| cell | iscellstr | isfield |
| --- | --- | --- |
| celldisp | struct | fieldnames |
| cellplot | rmfield | |
| cellstr | isstruct | |

| cell arrays { } |
| --- |
| dot operator for structs. |

## Exercises

- 1. Create the following cell array:
>> ca = {'abc', 11, 3:2:9, zeros(2)}
Use the `reshape` function to make a 2 x 2 matrix. Then, write an expression that would refer to just the last column of this cell array

- 2. Create a 2 x 2 cell array using the `cell` function and then put values in the individual elements. Then, insert a row in the middle so that the cell array is now 3 x 2.

- 3. Create a row vector cell array to store the string 'xyz', the number 33.3, the vector 26, and the logical expression 'a' < 'c'. Use the transpose operator to make this a column vector, and use `reshape` to make it a 2 x 2 matrix. Use `celldisp` to display all elements.

- 4. Create a cell array that stores phrases, such as:
- exclaimcell = {'Bravo', 'Fantastic job'};
- Pick a random phrase to print.
