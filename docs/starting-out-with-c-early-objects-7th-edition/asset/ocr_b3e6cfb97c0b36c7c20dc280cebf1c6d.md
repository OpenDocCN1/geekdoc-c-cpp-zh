```
}}
void addLine(LineCoord);
```

Initializing an array of coordinates in this manner and then adding it to the image map is very handy, and is a vast improvement over the cumbersome method of writing back-and-forth to add the coordinates to the image map one at a time.

```
LineArray::LineArray() {
    COORD pos;
    pos.X = 0;
    pos.Y = 0;
    pos.X = backXpos;
    pos.Y = backYpos;
    pos.X = 1;
    pos.Y = 1;
    // set backX, backY
    /* rest of the code is omitted */
}
```

The braces { } that go around a single COORD object are required by the C++ compiler when you add elements redundantly to insert, particularly when the array has a lot of elements. We will therefore consider an alternative notation for adding elements to an array that will allow us to declare an array of short integers to initialize an array of coordinates.

An array of two short integers and a COORD both consist of two short integers and C++ compilers store both in memory the same way. Once stored in memory, an array of 5 COORD objects and an array of 10 short integers are indistinguishable.

```
short int LineShorts[] = { 0, 0, 1, 2, 2, 3, 5, 1, -1 };
```

then the array LineShorts is indistinguishable from LineCoords in the way the two arrays are stored in memory. We can use this fact to find the address of any element in the LineCoords array that does not require as many braces. We add a second add member function to LineArray, one that takes an array of short ints as a parameter.

The new array of short ints can be converted its parameter to an array of COORD, and then calls the first add function.

```
void addShort( short& coordArray )
{
    COORD *pCoord = reinterpret_cast<COORD*>
    addShort(*pCoord);
}
```