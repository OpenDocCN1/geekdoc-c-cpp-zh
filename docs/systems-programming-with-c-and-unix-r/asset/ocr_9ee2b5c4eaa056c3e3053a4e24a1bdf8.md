include file may also define constants, structure definitions, macros, and global variable definitions used within the library. Once completed, the include and library files can be used like any other library.

The following code will be used to demonstrate the creation of a library:

```
```c
int Largest(int first, int second)
{
    if (first > second)
        return(1);
    else if (second > first)
        return(2);
    else
        return(0);
}
```
```

This function takes two integers as input, and returns 1 if the first is larger than the second, 2 if the second is larger than the first, and 0 if they are equal. If this code is stored in a file named largest.c, then it can be compiled into object code as follows:

```
```
ahover@video> ls
largest.c
ahover@video> gcc -c -largest.c
ahover@video> ls
largest.c  largest.o
ahover@video>
```
```

Normally, a library contains multiple object code files. The following additional code will be used to demonstrate:

```
```c
void HelloWorld()
{
    printf("Hello world\n");
}
```
```

```
```c
double SevenPointSeven()
{
    return(7.7);
}
```
```

The code for these two functions does not do anything particularly useful; it is used here only to demonstrate the creation of a library. If this code is stored in a file named two.c, then it can be compiled into object code as follows: