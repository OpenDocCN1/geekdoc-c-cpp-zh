# Appendix A MORE ABOUT POINTERS

Chapter 13 reviews the use of pointers as output and input/output parameters, function pointers, and as arrays and strings before presenting their use in dynamic memory allocation. In this appendix, we present two pointer topics not previously discussed—pointer arithmetic and a pointer to a pointer.

# Pointer Arithmetic

C permits application of the addition and subtraction operators to pointer operands if the pointers reference elements of an array. If p is a pointer to an array element, the value of the expression

```
p + 1
```

depends entirely on the size of the memory block occupied by one array element. C guarantees that if p is the address of an array's nth element, then p + 1 is the address of element n + 1.

# FIGURE A.1 Pointer Arithmetic Example

```
typedef struct {
   char name[STRSIZ];      /* equatorial diameter in km */
   double diameter;        /* number of moons */
   int moons;              /* years to orbit sun once */
   double orbit_time,      /* hours to complete one revolution on axis */
          rotation_time;   /* */
} planet_t;

. . .

planet_t pl[2] = {{"Earth", 12713.5, 1, 1.0, 24.0},
                  {"Jupiter", 142800.0, 4, 11.9, 9.925)};
```