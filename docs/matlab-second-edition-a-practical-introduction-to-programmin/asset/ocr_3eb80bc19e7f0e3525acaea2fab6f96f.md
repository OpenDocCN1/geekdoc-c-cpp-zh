The following is an example of initializing this data structure by preallocating:

```
>> cyls(3) = struct('code', 'c', 'dimensions',...
struct('rad', 3, 'height', 6), 'weight', 9);
>> cyls(1) = struct('code', 'x', 'dimensions',...
struct('rad', 3, 'height', 6), 'weight', 7);
>> cyls(2) = struct('code', 'a', 'dimensions',...
struct('rad', 4, 'height', 2), 'weight', 5);
```

Alternatively, it could be initialized by using the dot operator (which is not as efficient):

```
>> cyls(3).code = 'c';
>> cyls(3).dimensions.rad = 3;
>> cyls(3).dimensions.height = 6;
>> cyls(3).weight = 9;
>> cyls(1).code = 'x';
>> cyls(1).dimensions.rad = 3;
>> cyls(1).dimensions.height = 6;
>> cyls(1).weight = 7;
>> cyls(2).code = 'a';
>> cyls(2).dimensions.rad = 4;
>> cyls(2).dimensions.height = 2;
>> cyls(2).weight = 5;
```

There are several layers in this variable. For example,

+   - `cyls` is the entire data structure, which is a vector of structs
+   - `cyls(1)` is an individual element from the vector, which is a struct
+   - `cyls(2).code` is the code field from the struct `cyls(2)`; it is a character
+   - `cyls(3).dimensions` is the dimensions field from the struct `cyls(3)`; it is a struct itself
+   - `cyls(1).dimensions.rad` is the rad field that is from the struct `cyls(1).dimensions`; it is a double number

For these cylinders, one desired calculation may be the volume of each cylinder, which is defined as π * r^2 * h, where r is the radius and h is the height. The following function `printcylvols` prints the volume of each cylinder, along with its code for identification purposes. It calls a subfunction to calculate each volume.

```
printcylvols.m
function printcylvols(cyls)
% printcylvols prints the volumes of each cylinder
% in a specialized structure
% Format: printcylvols(cylinder structure)
```