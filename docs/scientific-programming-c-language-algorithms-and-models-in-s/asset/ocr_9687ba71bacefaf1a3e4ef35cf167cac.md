type, p. 259:

```
struct point{
    double x;
    double y;
};
struct point point1;
struct point *pPoint2;
```

In order to select a member of a structure, you can either start from the structure itself and use the . operator, or from the pointer to the structure and use the -> operator:

```
double a = point1.x;
double b = pPoint2->x;
```

The function system, p. 280, allows to execute commands of the operating system within the C code:

```
i = system("rm badfile.txt");
if (i != 0) {printf("Removal error.\n");}
```

Memory can be allocated dynamically (without initializing it to zero) with malloc, p. 280:

```
void *malloc(size_t numberOfBytes);
```

There also exists a memory allocation function initializing all allocated bytes to zero, p. 282:

```
void *calloc(size_t numberOfWords, size_t sizeOfWord);
```

The dynamically allocated memory needs to be freed with the function free, p. 283:

```
void free(void *p);
```

A dynamically allocated memory space can be enlarged with the function realloc, p. 283:

```
void *realloc(void *p, size_t totalSize);
```

It is possible to rename a variable type, p. 285:

```
typedef float position;
```

The syntax of a union is similar to the one of a struct, but it retains only one of its possible members (namely, the one which was last given a value). Thus, the memory space allocated to a union has a size equal to the one needed for its largest component, p. 370:

```
union chameleon{
    double green;
    int red;
};
```