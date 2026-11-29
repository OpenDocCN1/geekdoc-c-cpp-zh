
1634 That is, in the following declarations:

```
typedef T type_ident;
type_ident D;
```

type_ident is defined as a typedef name with the type specified by the declaration specifiers in T (known as T), and the identifier in D has the type ‘derived-declarator-type-list T’ where the derived-declarator-type-list is specified by the declarator D.

### Commentary

A declaration of the form type_ident D; is the only situation where two identifier tokens are adjacent in the preprocessed source.

### C++

This example and its associated definition of terms is not given in the C++ Standard.

1635 A typedef name shares the same name space as other identifiers declared in ordinary declarators.

### Commentary

This issue is discussed elsewhere.

1636 EXAMPLE 1 After

```
typedef int MILES, KLICKSP();
typedef struct { double hi, lo; } range;
```

The constructions

```
MILES distance;
extern KLICKSP *metricp;
range x;
range z, *zp;
```

are all valid declarations. The type of distance is int, that of metricp is pointer to function with no parameter specification returning int, and that of x and z is the specified structure; zp is a pointer to such a structure. The object distance has a type compatible with any other int object.

### Coding Guidelines

The use of uppercase in typedef names is discussed elsewhere.

1637 EXAMPLE 2 After the declarations

```
typedef struct s1 { int x; } t1, *tp1;
typedef struct s2 { int x; } t2, *tp2;
```

type t1 and the type pointed to by tp1 are compatible. Type t1 is also compatible with type struct s1, but not compatible with the types struct s2, t2, the type pointed to by tp2, or int.

### Coding Guidelines

The issue of different structure types declaring members having the same identifier spelling is discussed elsewhere.

1638 EXAMPLE 3 The following obscure constructions

```
typedef signed int t;
typedef int plain;
struct tag {
    unsigned t:4;
    const t:5;
    plain r:5;
};
```

declare a typedef name `t` with type `signed int`, a typedef name `plain` with type `int`, and a structure with three bit-field members, one named `t` that contains values in the range [0, 15], an unnamed const-qualified bit-field (which if it could be accessed) would contain values in either the range [-15, +15] or [-16, +15], and one named `r` that contains values in one of the ranges [0, 31], [-15, +15], or [-16, +15]. (The choice of range is implementation-defined.) The first two bit-field declarations differ in that `unsigned` is a type specifier (which forces `t` to be the name of a structure member), while `const` is a type qualifier (which modifies `t` which is still visible as a typedef name). If these declarations are followed in an inner scope by

```
t f(t (*));
long t;
```

then a function `f` is declared with type "function returning `signed int` with one unnamed parameter with type pointer to function returning `signed int` with one unnamed parameter with type `signed int`", and an identifier `t` with type `long int`.

### Coding Guidelines

The guideline recommendation dealing with the reuse of identifiers is applicable here.

### EXAMPLE 4

On the other hand, typedef names can be used to improve code readability. All three of the following declarations of the `signal` function specify exactly the same type, the first without making use of any typedef names.

```
typedef void fv(int), (*pfv)(int);
void (*(signal(int, void (*)(int))))(int);
fv *vsignal(int, fv *);
pfv vsignal(int, pfv);
```

### Commentary

The algorithm for locating the omitted identifier in abstract declarators can be used to locate the identifier declared by the declarator in complex declarations.

### EXAMPLE 5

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

### Other Languages

Some languages (e.g., Ada) support parameterized typedefs that allow information, such as array size, to be explicitly specified when the type is instantiated (i.e., when an object is declared using it).

### Coding Guidelines

At the time of this writing there is insufficient experience available with how variable length array types are used to know whether a guideline recommendation dealing with modifications to the values of objects used in the declaration of typedef names, such as `n` in the above example, is worthwhile.

## 6.7.8 Initialization

```
initializer:
  assignment-expression
  { initializer-list }
  { initializer-list , }
initializer-list:
  designation_opt initializer
  initializer-list , designation_opt initializer
designation:
  designator-list =
designator-list:
  designator
  designator-list designator
designator:
  [ constant-expression ]
  . identifier
```

### Commentary

The term designated initializer is sometimes used in discussions by members of the committee. However, the C Standard does not use or define this term, it uses the term designation initializer.

> A new feature of C99: Designated initializers provide a mechanism for initializing sparse arrays, a practice common in numerical programming. They add useful functionality that already exists in Fortran so that programmers migrating to C need not suffer the loss of a program-text-saving notational feature.

> This feature also allows initialization of sparse structures, common in systems programming, and allows initialization of unions via any member, regardless of whether or not it is the first member.

### C90

Support for designators in initializers is new in C99.

### C++

Support for designators in initializers is new in C99 and is not specified in the C++ Standard.

### Other Languages

Ada supports the initialization of multiple objects with a single value.

```
1 Total_val,
2 Total_average : INTEGER := 0;
```

Ada (and Extended Pascal) does not require that the name of the member be prefixed with the . token and uses the token => (Extended Pascal uses ; ), rather than =.

Extended Pascal supports the specification of default initial values in the definition of a type (that are then applied to objects defined to have that type).

The Fortran DATA statement is executed once, prior to program startup, and allows multiple objects to be initialized (sufficient values are used to initialize each object and it is the author's responsibility for ensuring that each value is used to initialize the intended object).

```
CHARACTER*5 NAME
INTEGER I, J, K
DATA NAME, I, J, K / 'DEREK', 1, 2, 3/
```

Ada, Extended Pascal, and Fortran (since the 1966 standard) all provide a method of specifying a range of array elements that are to be initialized with some value.

Algol 68 uses the token = to specify that the declared identifier is a constant, and := to specify that declared identifier is a variable with an initial value. For instance:

```
INT c = 5; # constant #
INT d = c + 1; # constant #
INT e := d; # initialized variable #
```

BCPL supports parallel declarations, for instance:

```
LET a, b, c = x, y, z; // declare a, b, and c, and then in some order assign x to a, y to b, and z to c
```

### Common Implementations

Some prestandard implementations (e.g., pcc) parsed initializers bottom-up, instead of top-down (as required by the standard). A few modern implementations provide an option to specify a bottom-up parse (e.g., the Diab Data C compiler[359] supports the -Xbottom-up-init option). For instance, in:

```
struct T { int a, b; };
struct {
    struct T c[2];
    struct T d[2];
} x = {
    (1, 2),
    (3, 4)
};
```

the initialization of x is equivalent to:

```
{ (1, 2), (0, 0) },
{ (3, 4), (0, 0) };
```

An implementation performing a bottom-up parse would treat it as being equivalent to:

```
{ (1, 2), (3, 4) },
{ (0, 0), (0, 0) };
```

gcc supports the use of a range notation in array initializer designators. For instance:

```
int my_array[100] = { (0 ... 99) = 1 };
int my_parts[PART_1 + PART_2] = { (0 ... PART_1-1) = 1,
(PART_1 ... PART_1+PART_2-1) = 2 };
```

### Coding Guidelines

Constant values often occur in initializer lists. Such occurrences may be the only instance of the constant value in the source, or the values appearing in the list may have semantic or mathematical associations with each other. In these cases the guideline recommendation that names be given to constants may not have a worthwhile benefit.
