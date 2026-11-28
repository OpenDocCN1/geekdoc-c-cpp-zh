```
{
    for(int k = 0; coordArray[k].X != -1; k++)
    {
        push_back(coordArray[k]);
    }
}
```

As an example, the line from (0, 0) to (3, 3) would be represented by the code

```
ImageMap line;
COORD lineCoords[] = {{0,0}, {1,1}, {2,2}, {3,3}, {-1,-1}};
line.add(lineCoords);
```

Initializing an array of coordinates in this manner and then adding it to the image map is very handy and is a vast improvement over the alternative of using push_back to add the coordinates to the image map one at a time:

```
ImageMap line;
COORD pos;
pos.X = 0;
pos.Y = 0;
line.push_back(pos);
pos.X = 1;
pos.Y = 1;
line.push_back(pos);
// Rest of the code is omitted
```

The braces {} that go around a single COORD object in the initialization of the lineCoords array are tedious to insert, particularly when the array has a lot of elements. We will therefore consider an alternative notation for initializing the image map. The alternative will allow us to use an array of short integers to initialize an array of coordinates.

An array of two short integers and a COORD object both consist of two short integers and C++ compilers store both in memory the same way. Once stored in memory, an array of 5 COORD objects is indistinguishable from an array of 10 short integers. If we write

```
short int lineShorts[] = {0, 0, 1, 1, 2, 2, 3, 3, -1, -1};
```

then the array lineShorts is indistinguishable from lineCoords in the way the two arrays are stored in memory. We can use this fact to find an alternative way of initializing image maps that does not require as many braces. We add a second add member function to ImageMap, one that takes an array of short int as a parameter. The new add function uses a cast to convert its parameter to an array of COORD and then calls the first add function.

```
void add(short *coordAsShorts)
{
    COORD *pCoord = reinterpret_cast<COORD *>(coordAsShorts);
    add(pCoord);
}
```

It will help you to understand why this code works if you remember that an array of COORD, which is what the member function add(COORD arr[]) expects, has the same type as a pointer to COORD.