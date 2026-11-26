We can copy or assign values to structures, only by means of a pointer pointing to them. They cannot be compared in a direct way. They can be used as function arguments, though, as well as be a function return value. Structures are different from arrays. Indeed, their name does not represent the pointer to the structure, but rather represents the full structure.

It is possible (and an interesting exercise for the reader) to write functions performing mathematical operations on structures of a given type. For example, we can use the following function to sum the coordinates of two points

```
struct point sumPoints(struct point pa, struct point pb) {
    struct point temporary;
    temporary.x = pa.x + pb.x;
    temporary.y = pa.y + pb.y;
    return temporary;
}
```

Note that in this function we used the entire structure and not just its pointers. This is often not the best choice. It is now easy to sum two structures.

```
struct point xPlusY = sumPoints(position1, position2);
```

# Hands on 9.6 - Operations on a struct

Write other functions performing interesting mathematical operations on a structure of the type point. For example, compute the square modulus of a given vector, or write functions performing a scalar or a vector product of three-dimensional vectors.

![](bbox=[0.105, 0.605, 0.305, 0.655])

Structures can be manipulated by means of their pointers:

```
struct point *pPoint;
pPoint = &position1;
```

assigning the address of the structure position1 to the variable pPoint.

We can call a structure member with the structure pointer followed by the symbol -> and the name of the member:

```
pPoint->x
```

For example, the three following statements are equivalent:

```
position1.x
(*pPoint).x
pPoint->x
```