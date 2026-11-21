```
>> clys(3) = struct('code', 'c', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 9);
>> clys(1) = struct('code', 'x', 'dimensions', ...
struct('rad', 3, 'height', 6), 'weight', 7);
>> clys(2) = struct('code', 'a', 'dimensions', ...
struct('rad', 4, 'height', 2), 'weight', 5);
```

There are several layers in this variable. For example:

+   - clys is the entire data structure, which is a vector of structs
+   - clys(1) is an individual element from the vector, which is a struct
+   - clys(2).code is the code field from the struct clys(2); it is a character
+   - clys(3).dimensions is the dimensions field from the struct clys(3); it is a struct itself
+   - clys(1).dimensions.rad is the rad field from the struct clys(1).dimensions; it is a double number.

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