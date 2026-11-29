declare a typedef name `t` with type `signed int`, a typedef name `plain` with type `int`, and a structure with three bit-field members, one named `t` that contains values in the range [0, 15], an unnamed const-qualified bit-field (which if it could be accessed) would contain values in either the range [-15, +15] or [-16, +15], and one named `r` that contains values in one of the ranges [0, 31], [-15, +15], or [-16, +15]. (The choice of range is implementation-defined.) The first two bit-field declarations differ in that `unsigned` is a type specifier (which forces `t` to be the name of a structure member), while `const` is a type qualifier (which modifies `t` which is still visible as a typedef name). If these declarations are followed in an inner scope by

```
t f(t (*));
long t;
```

then a function `f` is declared with type "function returning `signed int` with one unnamed parameter with type pointer to function returning `signed int` with one unnamed parameter with type `signed int`", and an identifier `t` with type `long int`.

# Coding Guidelines

The guideline recommendation dealing with the reuse of identifiers is applicable here.

# EXAMPLE 4

On the other hand, typedef names can be used to improve code readability. All three of the following declarations of the `signal` function specify exactly the same type, the first without making use of any typedef names.

```
typedef void fv(int), (*pfv)(int);
void (*(signal(int, void (*)(int))))(int);
fv *vsignal(int, fv *);
pfv vsignal(int, pfv);
```

# Commentary

The algorithm for locating the omitted identifier in abstract declarators can be used to locate the identifier declared by the declarator in complex declarations.

# EXAMPLE 5

If a typedef name denotes a variable length array type, the length of the array is fixed at the time the typedef name is defined, not each time it is used:

```
void copy(int n)
{
    typedef int B[n]; // B is n ints, n evaluated now
    n += 1; // a is n ints, without ++ 1
    B a; // a and B are different sizes
    for (int i = 1; i < n; i++)
        a[i-1] = b[i];
}
```

# Other Languages

Some languages (e.g., Ada) support parameterized typedefs that allow information, such as array size, to be explicitly specified when the type is instantiated (i.e., when an object is declared using it).

# Coding Guidelines

At the time of this writing there is insufficient experience available with how variable length array types are used to know whether a guideline recommendation dealing with modifications to the values of objects used in the declaration of typedef names, such as `n` in the above example, is worthwhile.

# 6.7.8 Initialization