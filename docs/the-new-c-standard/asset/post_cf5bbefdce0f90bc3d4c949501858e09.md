
These involve pointers and pointers to different structure types which are sometimes cast to each other's types. There can be several reasons for this usage, including:

- Sloppy programming, minimal change maintenance, or a temporary fix that becomes permanent; for instance, some form of tree data structure whose leaves have some structure type. An enhancement requires a new list of members representing completely different information, and rather than add these members to the existing structure, it is decided to create a new structure type (perhaps to save space). Changing the type of the member that points to the leaves, to have a union type (its members having the types of the two structures), would require changing accesses to that member to include the name of the appropriate union member. Existing code could remain unchanged if the existing member types remained the same. Any references to the new structure type is obtained by casting the original pointer type.

- Support for subtyping, inheritance, or class hierarchies—constructs not explicitly provided in the C language.

The following discussion is based on the research of Stiff et al. [137,1328] and others. [217] In:

```
typedef struct {
    int x,
        y;
    } Point;

void update_position(Point *);

typedef enum { RED, BLUE, GREEN } Color;

typedef struct {
    int x,
        y;
    Color c;
    } Color_Point;

typedef struct {
    Point where;
    Color c;
    } CW_Point;

typedef struct {
    char base[sizeof(Point)];
    Color c;
    } CA_Point;

void change_color(Color_Point *);

void f(void)
{
    Point a_point;
    Point *some_point;
    Color_Point a_color_point;
    CW_Point a_cw_point;
    /* ... */
    update_position((Point *)&a_color_point);
    update_position(&a_cw_point.where);
    /* ... */
    a_point = (Point *)&a_color_point; /* An upcast. */
    /* ... */
    change_color((Color_Point *)some_point); /* A downcast. */
}
```

the types Color_Point, CW_Point and CA_Point can be thought of as subtypes of Point, one having the same common initial sequence as Point (guaranteeing that the members x and y will have the same offsets) and the other making use of its definition. Both forms of definition are found in source code.

The issue is not about how the contents of structures are defined, but about how their usage may rely on the layout of their members in storage. For instance, developers who depend on member layout to reinterpret an object’s contents. In the above example a call to update_position requires an argument of type Point *. The design of the data structures for this program makes use of the fact that all members called x and y have the same relative offsets within their respective objects.

Commonly seen object-oriented practice is to allow objects of a derived class to be treated as if they were objects of a base class. Sometimes called an upcast (because a subtype, or class, is converted to a type or class). A conversion in the other direction, known as a downcast, is seen less often.

Discussing how members in one structure might occupy the same relative location (to the start of the structure) storage locations as members in another structure would normally bring howls of protest about unsafe practices. Rephrasing this discussion in terms of the object-oriented concepts of class hierarchies and inheritance lends respectability to the idea. The difference between this usage in C and C++ (or Java) is that there is no implicit language support for it. In the former case, the details have to be looked after by the developer. It is this dependency on the developer getting the layout correct that is the weakest link.

Duplicating sequences of members within different structures, as in the declaration of Color_Point, violates the single location principle, but has the advantage of removing the need for an additional dot selection in the member reference. Using a single declared type within different structures, as in CW_Point, is part of the fabric of normal software design and development, but has the disadvantage of requiring an additional member name to appear in an access.

Stiff et al. base the definition of the term physical type on the layout of the members in storage. The form of the declarations of the members within the structure is not part of its physical type. Upcasting does leave open the possibility of accessing storage that does not exist; for instance, if a pointer to an object of type Point is converted to a pointer to an object of type Color_Point, and the member c is subsequently accessed through this pointer.

## Usage

Measurements by Stiff et al. [1327] of 1.36 MLOC (the SPEC95 benchmarks, gcc, binutils, production code from a Lucent Technologies’ product and a few other programs) showed a total of 23,947 casts involving 2,020 unique types. For the void * ↔ struct * conversion, they found 2,753 upcasts (610 unique types), 2,788 downcasts (606 unique types), and 538 cases (60 unique types) where there was no matching between the associated up/down casts. For the struct * ↔ struct * conversions, they found 688 upcasts (78 unique types), 514 downcasts (66 unique types), and 515 cases (67 unique types) where there was no relationship associated with the types.

Two structures share a common initial sequence if corresponding members have compatible types (and, for bit-fields, the same widths) for a sequence of one or more initial members.

## Commentary

This defines the term common initial sequence.

The rationale given for the same representation and alignment requirements of signed/unsigned types given in footnote 31 does not apply to a common initial sequence. Neither is a special case called out, like that for arguments. Also the rationale given in footnote 39 for pointer to void does apply to a common initial sequence. There are additional type compatibility rules called out for pointer to void and other pointer types for some operators, but there are no rules called out for common initial sequences.

The requirement that successive members of the same structure have increasing addresses prevents an implementation from reordering members, in storage, to be different than how they appear in the source (unless it can deduce that such a reordering will not affect the external behavior of the program). The common initial sequence requirement thus reduces to requiring the same amount of padding between members.

> If two types T1 and T2 are the same type, then T1 and T2 are layout-compatible types.
> 3.9p11

> Two POD-structs share a common initial sequence if corresponding members have layout-compatible types (and, for bit-fields, the same widths) for a sequence of one or more initial members.
> 9.2p16

POD is an acronym for Plain Old Data type.

C++ requires that types be the same, while C requires type compatibility. If one member has an enumerated type and its corresponding member has the compatible integer type, C can treat these members as being part of a common initial sequence. C++ will not treat these members as being part of a common initial sequence.

## Common Implementations

In choosing the offset from the start of the structure of each structure member, all implementations known to your author only consider the type of that member. Members that appear later in a structure type do not affect the relative offset of members that appear before them. Translators that operate in a single pass have to assume that the initial members of all structure types might be part of a common initial sequence. In the following example the body of the function f is encountered before the translator finds out that objects it contains access types that are part of a common initial sequence.

```
struct t_1 {
    int mem_1;
    double mem_2;
    char mem_3;
    } g_1;
struct t_2 {
    int mem_4;
    double mem_5;
    long mem_6;
    } g_2;
void f (void)
{
    /* Code accessing g_1 and g_2, code generation needs member offset information */ }
    /* / Translator now finds out the types share a common initial sequence */
union {
    struct t_1 mem_7;
    struct t_2 mem_8;
    } u;
/* ... */
```

## Coding Guidelines

A common initial sequence presents a number of maintenance problems, which are all derived from the same requirement— the need to keep consistency between textually different parts of source code (and no translator diagnostics if there is no consistency). The sequence of preprocessing tokens forming a common initial sequence could be duplicated in each structure definition, or the common initial sequence could be held in its own source file and #included in all the structure type definitions that define the members it contains. Since the cost/benefit of the different approaches is unknown, and there is no established existing practice that addresses the software engineering issues associated with reliably maintaining a consistent common initial sequence, no recommendations are made here.

## Example
