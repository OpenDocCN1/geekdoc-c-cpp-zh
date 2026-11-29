
```
file_4.c
1 extern struct S4 {
2     struct S4 *mem;
3   } glob;
```

Enumeration constants always have an implied type of **int**.

The reply to DR #013 explains that the Committee feels the only reasonable solution is for the recursion to stop and the two types to be compatible.

## C90

> … if they have the same number of members, the same member names, and compatible member types;

The C90 Standard is lax in that it does not specify any correspondence for members defined in different structure types, their names and associated types.

## C++

> - each definition of D shall consist of the same sequence of tokens; and
> - in each definition of D, corresponding names, looked up according to 3.4, shall refer to an entity defined within the definition of D, or shall refer to the same entity, after overload resolution (13.3) and after matching of partial template specialization (14.8.3), except that a name can refer to a **const** object with internal or no linkage if the object has the same integral or enumeration type in all definitions of D, and the object is initialized with a constant expression (5.19), and the value (but not the address) of the object is used, and the object has the same value in all definitions of D; and

The C Standard specifies an effect, compatible types. The C++ Standard specifies an algorithm, the same sequence of tokens (not preprocessing tokens), which has several effects. The following source files are strictly conforming C, but undefined behavior in C++.

```
file_1.c
1 extern struct {
2     short s_mem1;
3   } glob;
```

```
file_2.c
1 extern struct {
2     short int s_mem1;
3   } glob;
```

> Two POD-struct (clause 9) types are layout-compatible if they have the same number of members, and corresponding members (in order) have layout-compatible types (3.9).

> Two POD-union (clause 9) types are layout-compatible if they have the same number of members, and corresponding members (in any order) have layout-compatible types (3.9).

Layout compatibility plays a role in interfacing C++ programs to other languages and involves types only. The names of members plays no part.

## Other Languages

Those languages that have a more sophisticated model of separate compilation usually ensure that textually, the same sequence of tokens is seen by all separately translated source files.

## Coding Guidelines

Using different names for corresponding members is unlikely to change the generated machine code. However, it could certainly be the cause of a great deal of developer confusion. The guideline recommendation specifying a single point of declaration is applicable here.

## Example

In the two files below the two declarations of x1 are compatible, but neither x2 or x3 are compatible across translation units.

```
file_1.c
1  extern struct S1 {
2      int m1;
3  } x1;
4  extern struct S2 {
5      int m1;
6  } x2;
7  extern struct S3 {
8      int m1;
9  } x3;
```

```
file_2.c
1  extern struct S1 {
2      int m1;
3  } x1;
4  extern struct S2 {
5      long m1;
6  } x2;
7  extern struct S3 {
8      int m_1;
9  } x3;
```

For two structures, corresponding members shall be declared in the same order.

## Commentary

On first reading this sentence appears to be back to front; shouldn't the order decide what the corresponding members are? In fact, the wording is a constructive definition of the term corresponding. The standard defines a set of requirements that must be met, not an algorithm for what to do. It is the developer's responsibility to ensure that the requirements are met. In the case of unnamed bit-fields, this ordering requirement means there is only one way of creating a correspondence that meets them.

These requirements ensure that members of the same structure type have the same offsets within different definitions (in different translation units) of that structure type. There is no corresponding requirement on union types because all members start at the same address offset. The order in which union members are declared makes no difference to their member storage layout.

Enumeration constants may also be declared in different orders within their respective enumerated type definitions.

## C90

> ... for two structures, the members shall be in the same order;

The C90 Standard is lax in that it does not specify how a correspondence is formed between members defined in different structure definitions. The following two source files could have been part of a strictly conforming program in C90. In C99 the behavior is undefined and, if the output depends on glob, the program will not be strictly conforming.

identifier 42: declared in the ...

members corresponding

bit-field 1111 unsigned

pointer 120: to union members can produce more dramatic layout

```
file_1.c
1 extern struct {
2     short s_mem1;
3     int i_mem2;
4 } glob;
```

```
file_2.c
1 extern struct {
2     int i_mem2;
3     short s_mem1;
4 } glob;
```

While the C90 Standard did not require an ordering of corresponding member names, developer expectations do. A diagnostic, issued by a C99 translator, for a declaration of the same object as a structure type with differing member orders, is likely to be welcomed by developers.

## Coding Guidelines

The guideline recommendation specifying a single point of declaration is applicable here. For each structure type, its member names are in their own unique name space. There is never an issue of other structure types, containing members using the same set of names, influencing other types.

423 identifier declared in one member

## Example

In the following example none of the members are not declared in the same order; however, it only matters in the case of structures.

```
file_1.c
1 extern struct S1 {
2     int m1;
3     char m2;
4 } x;
5 extern union U1 {
6     int m1;
7     char m2;
8 } y;
9
10 extern enum {E1, E2} z;
```

```
file_2.c
1 extern struct S2 {
2     char m2;
3     int m1;
4 } x;
5 extern union U1 {
6     char m2;
7     int m1;
8 } y;
9
10 extern enum {E2=1, E1=0} z;
```

638 For two structures or unions, corresponding bit-fields shall have the same widths.

## Commentary

The common initial sequence requirement ensures that the decision on where to allocate bit-fields within a storage unit is deterministic. If corresponding bit-fields have the same width they will be placed in the same location, relative to other members, in both structure types. In the case of union types a bit-field can occur in any position within the lowest address storage unit. Requiring that the members have the same width ensures that implementations assign them the same bit offsets within the storage unit.

1134 common initial sequence

## Common Implementations

Implementations assign locations within storage units to bit-fields based on their width (and type if non-`int` bit-fields are supported as an extension). These factors are dealt with by these type compatibility requirements.

## Coding Guidelines

The guideline recommendation specifying a single point of declaration is applicable here.

For two enumerations, corresponding members shall have the same values.

639

## Commentary

The only requirement is on the value, not on how that value was specified in the source. For instance, it could have been obtained through a direct assignment of any number of constant expressions (all returning the same value), or implicitly calculated to be one greater than the previous enumeration constant value.

### C90

> ... for two enumerations, the members shall have the same values.

The C90 Standard is lax in not explicitly specifying that the members with the same names have the same values.

### C++

> 3.2p5 — each definition of D shall consist of the same sequence of tokens; and

The C++ requirement is stricter than C. In the following two translation units, the object **e_glob** are not considered compatible in C++:

```
file_1.c
extern enum {A = 1, B = 2} e_glob;

file_2.c
extern enum {B= 2, A = 1} e_glob;
```

## Common Implementations

The debugging information written out to the object file in some implementations uses an implied enumeration constant ordering (i.e., that given in the definition). This can cause some inconsistencies in the display of enumeration constants, but debuggers are outside the scope of the standard.

## Coding Guidelines

The guideline recommendation specifying a single point of declaration is applicable here.

## Example

In the following two files members having the same name appear in the same order, but their values are different.

```
file_1.c
extern enum {E1, E2} z;

file_2.c
extern enum {E1 = 99, E2} z;
```
