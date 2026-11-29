struct type incomplete until }

The type is incomplete until after the `}` that terminates the list.

# Commentary

This sentence is a special case of one discussed elsewhere.

# Example

```
struct S {
    int ml;
    struct S m2; /* m2 refers to an incomplete type (a constraint violation). */
} /* S is complete now. */;
struct T {
    int ml;
} x = { sizeof(struct T) }; /* sizeof a completed type. */
```

In the second definition the closing `}` (the one before the x) completes the type and the `sizeof` operator can be applied to the type.

struct member type

A member of a structure or union may have any object type other than a variably modified type.<sup>(105)</sup>

# Commentary

Other types are covered by a constraint. As the discussion for that C sentence points out, the intent is to enable a translator to assign storage offsets to members at translation time. Apart from the special case of the last member, the use of variably modified types would prevent a translator assigning offsets to members (because their size is not known at translation time).

# C90

Support for variably modified types is new in C99.

# C++

Support for variably modified types is new in C99 and they are not specified in the C++ Standard.

# Other Languages

Java uses references for all non-primitive types. Storage for members having such types need not be allocated in the class type that contains the member declaration and there is no requirement that the number of elements allocated to a member having array type be known at translation time.

Table 1403.1: Occurence of structure member types (as a percentage of the types of all such members). Based on the translated form of this book's benchmark programs.

| Type | % | Type | % | Type | % | Type | % |
|---|---|---|---|---|---|---|---|
| int | 15.8 | unsigned short | 7.7 | char * | 2.3 | void (*) | 1.3 |
| other-types | 12.7 | struct | 7.2 | enum | 1.9 | float | 1.2 |
| unsigned char | 11.1 | unsigned long | 5.2 | long | 1.8 | short | 1.0 |
| unsigned int | 10.4 | unsigned | 4.0 | char | 1.8 | int () | 1.0 |
| struct * | 8.8 | unsigned char [] | 3.1 | char [] | 1.5 | | |