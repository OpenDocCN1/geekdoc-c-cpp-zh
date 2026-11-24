
## Exercise Questions

## Conceptual Questions and Answers

- 10. Structure definition does not reserve any space in memory.
- 11. It is not possible to initialize the structure members during the structure definition.
- 12. The structure members cannot be initialized during the structure definition, but the members of a structure object can be initialized by providing an initialization list.
- 13. An unnamed structure type is also known as an anonymous structure type.
- 14. The member of a structure object can be accessed by using: direct member access operator or indirect member access operator.
- 15. A structure object can be assigned to a structure variable of the same type.
- 16. An assignment operator when applied on structure variables performs member-by-member copy.
- 17. The member of a structure object can be byte aligned or machine-word boundary aligned.
- 18. If the members of a structure object are machine-word boundary aligned, the padding bytes can appear in between two structure members or after the last structure member.
- 19. The sizeof operator when applied on a structure object includes the space taken by internal and trailing padding.
- 20. The use of the equality operator on operands of a structure type is not allowed.
- 21. An operation that is applicable on an object of a particular type can be applied on a structure member of that type.
- 22. Like a pointer to any other type, it is possible to create a pointer to a structure type as well.
- 23. It is possible to define a structure type within the declaration-list of another structure-type definition.
- 24. Unions are similar to structures except that memory is shared among all the members.
- 25. The amount of memory allocated to a union object is the amount necessary to contain its largest member.
- 26. Only the first member of a union object can be initialized.
- 27. Unions are extensively used in interrupt programming.
- 28. Enumerations provide another way to create a user-defined type. An enumeration type is designed for variables that can have a limited set of values.
- 29. In a structure or a union declaration-list, it is possible to specify for a member, the number of bits that it will take in the memory. Such a member is called a bit-field.
- 30. Bit-fields help in packing several objects into a single unit.

- 1. I know that C language provides a rich set of primitive and derived data types for the efficient storage and manipulation of the data. Unfortunately, none of the primitive or derived data types suit my requirements. What should I do so that I can efficiently store and manipulate the data?

C language provides a rich set of primitive and derived data types for the efficient storage and manipulation of the data. Even then, in case these data types do not suit your requirements, you can define new data types. These new data types are known as user-defined data types. In C language, the user-defined data types can be created by using structures, unions and enumerations.

Functions are created for the operations allowed on these data types. These user-defined data types along with the defined functions can be used for the efficient storage and manipulation of the data.

- 2. What are aggregate types?
Aggregate types represent multiple values of the same type or of different types. Aggregate types include arrays and structures. Arrays are used to represent multiple values of the same type, while structures are used to represent multiple values of the same type or of different types.

- 3. Like structure type, union type also contains a number of members, possibly of different types. Then, why does the aggregate type not include union type?
Aggregate type does not include a union type because an object of a union type can contain only one member at a time.

- 4. What are anonymous structures?
Unnamed structures are known as anonymous structures. The tag-names are not specified while defining anonymous structures.

- 5. Consider the following piece of code:
```c
struct complex
{
int re;
int im;
}
main()
{
struct complex no1=(2.3), no2=(4.5);
printf("The sum of complex numbers is %f+%di",no1.re+no2.re, no1.im+no2.im);
}
```

We know that the structure-type definition is a statement and must be terminated with a semicolon. However, Turbo C 3.0 compiler on compiling the above-mentioned code gives no error, although the structure-type definition is not terminated with a semicolon. Why? Can it be avoided to terminate a structure definition with a semicolon?

The Turbo C 3.0 compiler does not show any error because it interprets the structure-type definition as a return type of the function main. This does not mean that the structure definition should not be terminated with a semicolon. The missing semicolon at the end of a structure definition would lead to a compilation error in the following cases:

- 1. Some compilers (e.g. Borland Turbo C 4.5) do not allow the return type of the function main to be any other type except int. In such cases, the mentioned piece of code on compilation gives an error. Hence, the mentioned piece of code will not work with all the compilers.

- 2. If there is some declaration statement present after the structure definition with a missing terminating semicolon (as shown below), there will be a compilation error even if it is compiled with a Borland Turbo C 3.0 compiler.
```c
struct complex
{
int re;
int im;
} /* The missing semicolon will lead to a compilation error */
int somevariable; /* Declaration statement */
main()
{
// Statements
}
```

- 6. I have written the following piece of code:
```c
struct type
{
char a;
int b;
float c;
};
type variable;
```

The mentioned piece of code does not work and gives a compilation error. Why? How can I rectify it?

In C language it is not allowed to declare an object of the defined structure type only by using its tag-name without using the keyword struct. Hence, the statement type variable; is erroneous. There are two ways to rectify this problem:

- 1. Using the keyword struct: Use the keyword struct to declare the object variable of the defined structure type. Hence, the statement type variable; should be written as struct type variable;

- 2. Using the storage class specifier typedef: Use the storage class specifier typedef to construct a syntactically convenient alias name for the defined structure type and then declare an object using the alias name. The storage class specifier typedef can be used either at the time of the structure definition or after the structure definition in a separate statement as shown below:

| typedef struct type | struct type |
|---|---|
| { | { |
| char a; | char a; |
| int b; | int b; |
| float c; | float c; |
| }; | }; |
| type variable; // Object declaration | typedef struct type type variable; // Object declaration |
| (a) typedef used at the time of structure definition | (b) typedef used after the structure definition in a separate statement |

- 7. I know that a function cannot be defined within another function. However, can I define a structure type within another structure-type definition?

Yes, a structure type can be defined within another structure-type definition. For example, the structure definitions struct registers, struct word_registers, struct byte_registers shown below are perfectly valid:
```c
struct registers
{
struct word_registers {unsigned int ax, bx, cx, dx, si, di, cflags, flags} x;
struct byte_registers {unsigned char al, ah, bl, bh, cl, ch, dl, dh} h;
};
```

- 8. Why does a structure not have an instance of itself?

- 9. Can a structure have a pointer to itself?

Yes, a structure can have a pointer to an instance of itself. Such a structure is known as a self-referential structure.

- 10. I know that the sizeof operator when applied on the structures returns the total memory space required by all of its members. I have applied the sizeof operator on an object of the following structure type:

```c
struct fields
{
 char a;
 int b;
 char c;
 float d;
 };
```

The sizeof operator is returning a size larger than the sum of size of all the fields. Why? How can I rectify this problem?

A structure may have internal and trailing padding to align the structure members with the machine-word boundaries. The sizeof operator counts these internal and trailing padding bytes as well. Thus, the sizeof returns a size larger than the sum of size of all the fields of the structure. This problem can be rectified by byte aligning of the members of the structure so that there is no padding. The members of a structure can be byte aligned by using #pragma option -a- (if working with Borland Turbo C 3.0/4.5) or #pragma pack() (if working with MS-VC++ 6.0).

- 11. I have defined two structure types struct type1 and struct type2 as given below.

```c
struct type1
{
 long a;
 short b;
 char c;
 };

 struct type2
{
 char c;
 long a;
 short b;
 };
```

Both the types have the same members but listed in a different order. Would the sizeof operator return the size of both the types to be same?

No, the sizeof operator would not necessarily return the same size for both the defined structure types. If the members of the structure types are machine-word boundary aligned, the structure members may have the padding in between or at the end. The padding depends upon the order in which the members of a structure are placed in the structure-type definition. For example, if MS-VC++ 6.0 compiler is used and the pack size is 4 bytes, an object of the type struct type1 will be stored in the memory as:

| | a | | | b | | c | |
|---|---|---|---|---|---|---|---|---|
| 1001 | 1000 | 1001 | 1000 | 0000 | 1111 | 1001 | H |
| 2400 | 2401 | 2402 | 2403 | 2404 | 2405 | 2406 | 2407 |

An object of the structure type struct type2 will be stored in the memory as:

| c | | | | a | | | | b | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1011 | H | H | H | 1001 | 1000 | 0111 | 0000 | 0000 | 1111 | H | H |
| 2400 | 2401 | 2402 | 2403 | 2404 | 2405 | 2406 | 2407 | 2408 | 2409 | 2410 | 2411 |
