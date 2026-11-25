A catch block is the block immediately following a try block, in which exceptions are handled. For example:

```
try
{
    someDangerousFunction();
}
catch(outOfMemory)
{
    // take action to recover from low memory condition
}
catch(fileNotFound)
{
    // take action when a file is not found
}
```

The basic steps in using exceptions are these:

+   1. Identify those areas of the program in which you begin an operation that might raise an exception, and put them in try blocks.

+   2. Create catch blocks to catch the exceptions if they are thrown, to clean up allocated memory, and to inform the user as appropriate.

The Exception program in Listing 24.1 illustrates the use of both try blocks and catch blocks.

> **By the Way**
> 
> When an exception is thrown (or raised), control transfers to the catch block immediately following the current try block.

# LISTING 24.1 The Full Text of Exception.cpp

```
1: #include <iostream>
2:
3: const int defaultSize = 10;
4:
5: // define the exception class
6: class XBoundary
7: {
8: public:
9:     XBoundary() {}
10:     ~XBoundary() {}
11: private:
12: };
13:
14: class Array
15: {
16: public:
17:     // constructors
18:     Array(int size = defaultSize);
19:     Array(const Array& rhs);
20:     ~Array() { delete [] pType; }
21:
22:     // operators
23:     Array& operator=(const Array&);
```