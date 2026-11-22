
this page intentionally left blank

## Pointer Arithmetic

C permits application of the addition and subtraction operators to pointer operands if the pointers reference elements of an array. If p is a pointer to an array element, the value of the expression
p + 1
depends entirely on the size of the memory block occupied by one array element. C guarantees that if p is the address of an array's nth element, then p + 1 is the address
of element n + 1.

### FIGURE A.1 Pointer Arithmetic Example

```
typedef struct {
    char name[STRSIZE];        /* equatorial diameter in km */
    double diameter;           /* number of moons */
    int moons;                 /* years to orbit sun once */
    double orbit_time,         /* hours to complete one revolution on axis */
           rotation_time;      /* */
} planet_t;
. . .
planet_t pl[2] = {{"Earth", 12713.5, 1, 1.0, 24.0},
                 {"Jupiter", 142800.0, 4, 11.9, 9.925}};
```

### FIGURE A.1 (continued)

```
int nm[5] = { 4, 8, 10, 16, 22};
planet_t *p;
int *np;

p = pl + 1;
np = nm + 1;
printf("sizeof (planet_t) = %d    sizeof (int) = %d\n",
       sizeof (planet_t), sizeof (int));
printf("pl = %d    nm = %d\n", pl, nm);
printf("p = %d (pl + %d)    ", p, (int)p - (int)pl);
printf("np = %d (nm + %d)\n", np, (int)np - (int)nm);
printf("p - pl = %d\n", p - pl);
```

An example to illustrate the role of context in the evaluation of a pointer expression follows. In Fig. A.1, our example uses two arrays: pl, which is an array of pointers, and nm, which is an array of integers. Figure A.2 shows the values of pointers p and np after they are assigned 1 more than pl and nm, respectively. In Fig. A.3, we see possible output produced when our example prints the contents of the four pointer variables as integers. We also see the effect of pointer subtraction on two pointers of the same type.

### FIGURE A.2 Memory Snapshot at Completion of Pointer Arithmetic Example

![](img/e2e5ec857f54673e4aa2136a3f11f564_790_0.png)

### FIGURE A.3 Output from Pointer Arithmetic Example

```
sizeof (planet_t) = 48         sizeof (int) = 4
pl = 2145835092                  nm = 2145835316
p = 2145835140 (pl + 48)         np = 2145835320 (nm + 4)
p - pl = 1
```

## Pointer to a Pointer

Since C uses pointers that are under programmer control both for output and input/output parameters and for access to dynamically allocated memory such as the nodes of a linked list, sometimes the occasion arises where a pointer variable that accesses dynamically allocated memory must be passed as an output or input/output argument to a function. Passing the address of a pointer variable creates a pointer to a pointer, a concept that requires very careful programming.

In Chapter 13, we implemented the stack data structure using a linked list. However, we hid this implementation detail from the client program by embedding the stack's top pointer in a stack_t structure type as illustrated below in Fig. A.4.

In Fig. A.5, we show an implementation of push and pop that uses the linked list without embedding it in a stack_t structure type. Since push and pop take the stack as an input/output parameter, these parameters are represented as pointers to pointers to type stack_node_t **. Figure A.6 illustrates the appearance of memory in the middle of the fourth call to push in main, just prior to the last assignment statement in the code of function push.

### FIGURE A.4 Structure Types for a Linked List Implementation of a Stack

```
typedef char stack_element_t;

typedef struct stack_node_s {
    stack_element_t element;
    struct stack_node_s *restp;
} stack_node_t;

typedef struct {
    stack_node_t *topp;
} stack_t;
```

### FIGURE A.5 Functions push and pop That Use a Linked List as a Stack

```
/*
 * Creates and manipulates a stack of characters implemented as
 * a linked list of nodes
 */
/* #include <stdio.h>
#include <stdlib> */
/* stack data structure and operations */
typedef char stack_element_t;
typedef struct stack_node_s {
   stack_element_t element;
   struct stack_node_s *restp;
} stack_node_t;

void push(stack_node_t **top_stackpp, stack_element_t c);
stack_element_t pop(stack_node_t **top_stackpp);

int
main(void)
{
   stack_node_t *stackp = NULL;

   /* Builds stack of four characters */
   push(&stackp, '2');
   push(&stackp, '*');
   push(&stackp, 'C');
   push(&stackp, '/'); /* Figure A.6 shows memory */
   push(&stackp, '/'); /* during this call */

   /* Empties stack element by element */
   printf("\nEmptying stack: \n");
   while (stackp != NULL) {
      printf("%c\n", pop(&stackp));
   }

   return (0);
}
```

### FIGURE A.5 (continued)

```
/*
 * The value in c is placed on top of the stack implemented as
 * a linked list of nodes accessed through top_stackpp
 */
void
push(stack_node_t **top_stackpp, /* input/output - stack     */
     stack_element_t c)          /* input     - element to add */
{
    stack_node_t *newp;          /* pointer to new stack node */

    /* Creates and defines new node */
    newp = (stack_node_t *)malloc(sizeof (stack_node_t));
    newp->element = c;
    newp->restp = *top_stackpp;

    /* Sets stack top pointer to point to new node */
    *top_stackpp = newp;
}
```

```
/* Removes and frees top node of stack, returning character value
 * stored there.
 *
 * Pre:  the stack is not empty
 */
stack_element_t
pop(stack_node_t **top_stackpp)  /* input/output - stack     */
{
    stack_node_t *to_free;       /* pointer to node removed  */
    stack_element_t ans;         /* value at top of stack    */

    to_free = *top_stackpp;      /* saves pointer to node    */
                                 /* being deleted            */
    ans = to_free->element;      /* retrieves value to return*/
    *top_stackpp = to_free->restp; /* deletes top node       */
    free(to_free);               /* deallocates space        */

    return (ans);
}
```

### FIGURE A.6 Memory During Use of Pointer to Pointer

![](img/e2e5ec857f54673e4aa2136a3f11f564_794_0.png)

## Appendix B

### ANSI C STANDARD LIBRARIES

### LIBRARY FACILITIES ALPHABETIZED BY NAME

| Syntax | Header File | Purpose |
|---|---|---|
| `void abort(void);` | `stdlib.h` | Abnormally terminates a program. |
| `int abs(int x);` | `stdlib.h` | Returns the absolute value of an integer. |
| `double acos(double x);` | `math.h` | Returns the arc cosine of the input value (argument must be in the range -1 to 1). |
| `char *asctime (const struct tm *tblock);` | `time.h` | Converts a time stored as structure in `*tblock` to a 26-character string. |
| `double asin(double x);` | `math.h` | Returns the arc sine of the input value (argument must be in the range -1 to 1). |
| `void assert(int test);` | `assert.h` | If `test` evaluates to zero, `assert` prints a message on `stderr` and aborts the program. |
| `double atan(double x);` | `math.h` | Calculates the arc tangent of the input value. |
| `double atan2(double y, double x);` | `math.h` | Calculates the arc tangent of y/x. |
| `int atexit(void (*func)(void));` | `stdlib.h` | Registers a function to be called at normal program termination. |
| `double atof(const char *s);` | `math.h` | Converts a string pointed to by `s` to `double`. |
| `int atoi(const char *s);` | `stdlib.h` | Converts a string pointed to by `s` to `int`. |
| `long int atol(const char *s);` | `stdlib.h` | Converts a string pointed to by `s` to `long int`. |
| `void *bsearch(const void *key, const void *base, size_t nelem, size_t width, int (*fcmp)(const void *, const void *));` | `stdlib.h` | Binary search of the sorted array `base`; returns the address of the first entry in the array that matches the search key using the comparison routine `*fcmp`; if no match is found, returns 0. |

*This table has been adapted from the Borland C++ Library Reference Manual with permission of Borland International, Inc. 'size_t' is a type used for memory object sizes and repeat counts.
