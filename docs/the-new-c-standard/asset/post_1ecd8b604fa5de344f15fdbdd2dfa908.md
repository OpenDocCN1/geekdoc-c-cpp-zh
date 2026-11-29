
## Other Languages

While other languages containing a built-in complex type may not use this terminology, developers are likely to use it (because of its mathematical usage).

## Coding Guidelines

Developers using complex types are likely to be familiar with the concept of *domain* from their mathematical education.

> The **void** type comprises an empty set of values;

## Commentary

Because types are defined in terms of values they can represent and operations that can be performed on them, the standard has to say what the **void** type can represent.

The **void** keyword plays many roles. It is the placeholder used to specify that a function returns no value, or that a function takes no parameters. It provides a means of explicitly throwing a value away (using a cast). It can also be used, in association with pointers, as a method of specifying that no information is known about the pointed-to object (pointer to a so-called *opaque* type).

The use of **void** in function return types and parameter definitions was made necessary because nothing appearing in these contexts had an implicit meaning—function returning **int** (not supported in C99) and function taking unknown parameters, respectively.

## C90

The **void** type was introduced by the C90 Committee. It was not defined by the base document.

## Other Languages

The keyword **void** is unique to C (and C++). Some other languages fill the role it plays (primarily in the creation of a generic pointer type) by specifying that no keyword appear. CHILL defines a different keyword, **PTR**, for use in this pointer role. Other languages that support a generic pointer type, or have special rules for handling pointers for recursive data structures use concepts that are similar to those that apply to the void type.

## Coding Guidelines

The **void** type can be used to create an anonymous pointer type or a generic pointer type. The difference between these is intent. In one case there is the desire to hide information and in the other a desire to be able to accept any pointer type in a given context. It can be very difficult, when looking at source code, to tell the difference between these two uses.

Restricting access to implementation details (through information-hiding) is one way of reducing low-level coupling between different parts of a program. The authors of library functions (either third-party or project-specific) may want to offer a generalized interface to maximize the likelihood of meeting their users' needs without having to provide a different function for every type. Where the calling source code is known, is the use of pointers to **void** a lazy approach to passing information around or is it good design practice for future expansion? These issues are higher-level design issues that are outside of the scope of this book.

## Usage

Information on keyword usage is given elsewhere (see Table 539.1, Table 758.1, Table 788.1, Table 1003.1, Table 1005.1, and Table 1134.1).

> it is an incomplete type that cannot be completed.

## Commentary

The concept of an incomplete type was not defined in the base document, it was introduced in C90. Defining **void** to be an incomplete type removes the need for lots of special case wording in the standard. A developer defining an object to have the **void** type makes no sense (there are situations where it is of use to the implementation). But because it is an incomplete type, the wording that disallows objects having an incomplete type comes into play; there is no need to introduce extra wording to disallow objects being declared to have the **void** type. Being able to complete the **void** type would destroy the purpose of defining it to be incomplete in the first place.

**525** Any number of *derived types* can be constructed from the object, function, and incomplete types, as follows:

### Commentary

This defines the term *derived types*. The rules for deciding whether two derived types are compatible are discussed in the clauses for those types.

The translation limits clause places a minimum implementation limit on the complexity of a type and the number of external and block scope identifiers. However, there is no explicit limit on the number of types in a translation unit. Anonymous structure and union declarations, which don't declare any identifiers, in theory consume no memory; a translator can free up all the storage associated with them (but such issues are outside the scope of the standard).

### C++

C++ has derived classes, but it does not define derived types as such. The term *compound types* fills a similar role:

> *Compound types can be constructed in the following ways:*
> 
> 3.9.2p1

### Other Languages

Most languages allow some form of derived types to be built from the basic types predefined by the language. Not all languages support the range of possibilities available in C, while some languages define kinds of derived types not available in C— for instance, sets, tuples, and lists (as built-in types).

### Common Implementations

The number of derived types is usually limited by the amount of storage available to the translator. In most cases this is likely to be large.

### Coding Guidelines

The term *derived type* is not commonly used by developers. It only tends to crop up in technical discussions involving the C Standard by the Committee.

Derived types are not necessary for the implementation of any application; in theory, an integer type is sufficient. What derived types provide is a mechanism for more directly representing both how an application domain organizes its data and the data structures defined by algorithms (e.g., a linked list) used in implementing an application. Which derived types to define is usually a high-level design issue and is outside the scope of this book. Here we limit ourselves to pointing out constructions that have been known to cause problems in the past.

Table **525.1**: Occurrence of derived types in various declaration contexts (as a percentage of all derived types appearing in all of these contexts, e.g., int **p[2] is counted as two pointer types and one array type). Based on the translated form of this book's benchmark programs.

| Type | Block Scope | Parameter | File Scope | *type*<sup>26d</sup> | Member | Total |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *o* | 30.4 | 37.6 | 3.1 | 0.8 | 5.6 | 77.5 |
| *array* | 3.3 | 0.0 | 4.4 | 0.0 | 3.0 | 10.8 |
| **struct** | 3.7 | 0.1 | 2.4 | 2.3 | 2.6 | 11.2 |
| **union** | 0.2 | 0.0 | 0.0 | 0.1 | 0.2 | 0.5 |
| **Total** | 37.7 | 37.8 | 10.0 | 3.3 | 11.3 | |

**526** — An *array type* describes a contiguously allocated nonempty set of objects with a particular member object type, called the *element type*. <sup>30c</sup>

## Commentary

This defines the terms *array type* and *element type*.

Although array types can appear in declarations, they do not often appear as the types of operands. This is because an occurrence, in an expression context, of an object declared to have an array type is often converted into a pointer to its first element. Because of this conversion, arrays in C are often said to be second-class citizens (types). Note that the element type cannot be an incomplete or function type. The standard also specifies a lot of implementation details on how arrays are laid out in storage.

## Other Languages

Nearly every language in existence has arrays in one form or another. Many languages treat arrays as having the properties listed here. A few languages simply treat them as a way of denoting a list of locations that may hold values (e.g., Awk and Perl allow the index expression to be a string); it is possible for each element to have a different type and the number of elements to change during program execution. A few languages restrict the element type to an arithmetic type—for instance, Fortran (prior to Fortran 90). The Java reference model does not require that array elements be contiguously allocated. In the case of multidimensional arrays there are implementation advantages to keeping each slice separate (in a garbage collected storage environment it keeps storage allocation requests small).

## Coding Guidelines

The decision to use an array type rather than a structure type is usually based on answers to the following questions:

- Is more than one element of the same type needed?
- Are the individual elements anonymous?
- Do all the elements represent the same applications-domain concept?
- Will individual elements be accessed as a sequence (e.g., indexed with a loop-control variable).

If the individual elements are not anonymous, they might better be represented as a structure type containing two members, for instance, the *x* and *y* coordinates of a location. The names of the elements also provide a useful aid to remembering what is being represented. In those cases where array elements are used to denote different kinds of information, macros can be used to hide the implementation details. In the following an array holds color and height information. Using macros removes the need to remember which element of the array holds which kind of information. Using enumeration constants is another technique, but it requires the developer to remember that the information is held in an array (and also requires a greater number of modifications if the underlying representation changes):

```c
#define COLOR(x) (x[0])
#define HEIGHT(x) (x[1])

enum {i_color, i_height};

extern int abc_info[2];

void f(void)
{
  int cur_color = COLOR(abc_info);
  int this_color = abc_info[i_color];
}
```

Array types are sometimes the type of choice when sharing data between different platforms (that may use different processors) or between applications written in different languages. The relative position of each element is known, making it easy to code access mechanisms to.

![](img/6ea6e31db55f4232776e312caa41a33e_517_0.png)

![](img/6ea6e31db55f4232776e312caa41a33e_517_1.png)

![](img/6ea6e31db55f4232776e312caa41a33e_517_2.png)
