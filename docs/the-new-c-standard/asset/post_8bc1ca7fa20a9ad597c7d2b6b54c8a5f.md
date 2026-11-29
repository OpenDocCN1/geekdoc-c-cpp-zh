
## Common Implementations

A few implementations (e.g., gcc) support casting constants to floating types.

More latitude is permitted for constant expressions in initializers.

## Commentary

The C language specification of initializers does not require translation-time knowledge of their values. The initialization can be evaluated as part of program's startup, allowing translators to treat initializers like any other expression. For instance, a translator need not concern itself with how many digits are significant in the evaluation of:

```
int x = (int)(1.0/3.0 + 2.0/3.0);
```

## C++

Other expressions are considered constant-expressions only for the purpose of non-local static object initialization (3.6.2).

## Other Languages

Most languages that support the use of initializers in declarations allow noninteger types to be assigned values having the appropriate type.

Such a constant expression shall be, or evaluate to, one of the following:

## Commentary

As well as evaluating to one of the constructs on this list, the type of the constant expression also has to be compatible with the type of the object it is initializing.

- an arithmetic constant expression,

## Commentary

This case is discussed elsewhere.

- a null pointer constant,

## Commentary

The standard specifies two possible token sequences that can be used to represent the null pointer constant.

96 The operand of a sizeof operator is usually not evaluated (6.5.3.4).

## Commentary

The only time the operand of a sizeof operator may need to be evaluated is if its operand contains a VLA. If the operand of the sizeof operator contains a VLA, it is not a constant expression and must be evaluated at execution time.

## C90

The operand of a sizeof operator is not evaluated (6.3.3.4) and thus any operator in 6.3 may be used.

Unless the operand contains a VLA, which is new in C99, it will still not be evaluated.

## C++

The operand is never evaluated in C++. This difference was needed in C99 because of the introduction of variable length array types.

1395 An integer constant expression is used to specify the size of a bit-field member of a structure, the value of an enumeration constant, the size of an array, or the value of a case constant.

## Commentary

This is a partial list of all places where the standard requires an integer constant expression (arrays having block scope no longer require their size to be specified using an integer constant expression).

## Other Languages

Some other languages require translation-time constant expressions (in some cases constants) in these contexts, while others support execution-time values in these contexts (or their equivalent forms).

1336 Further constraints that apply to the integer constant expressions used in conditional-inclusion preprocessing directives are discussed in 6.10.1.

## Commentary

These constraints are a result of the preprocessor having less information available to it and are discussed elsewhere.

- 1337 — an address constant, or

## Commentary

This is discussed elsewhere.

- 1338 — an address constant for an object type plus or minus an integer constant expression.

## Commentary

An algorithm may call for the initialization value of the object being defined, with pointer type, to point to an element of an object other than its first. While recognizing the developer’s desire for such functionality the Committee was aware that not all linkers were capable of providing it. They also recognized the commercial impracticality of requiring vendors to provide a linker to replace the one provided by the vendor of the host environment. It was believed that the majority of existing linkers supported a method of adding constant offsets to an existing address. This C sentence reflects this availability.

The requirement that the result of pointer arithmetic still point within (or one past the end of) the original object still apply.

## C++

The C++ language requires that vendors provide a linker for a variety of reasons; for instance, support for name mangling.

## Other Languages

Some languages effectively support such initializers because they allow the address of an element of an array or member of a structure to be used as an address constant.

## Common Implementations

An implementation’s support for additional forms of address constant is likely to be dictated by the functionality available in the linker used.

## Example

```
extern int glob;
static int *p = &glob + (sizeof(int) * 2);
```

An arithmetic constant expression shall have arithmetic type and shall only have operands that are integer constants, floating constants, enumeration constants, character constants, and sizeof expressions.

## Commentary

This defines the term arithmetic constant expression. An arithmetic constant expression is a more general kind of constant expression than an integer constant expression in that the restrictions on operands having a floating type have been lifted. Annex F, of the C Standard, also discusses arithmetic constant expressions.

Cast operators in an arithmetic constant expression shall only convert arithmetic types to arithmetic types, except as part of an operand to a sizeof operator whose result is an integer constant.

## Commentary

This specification is a more generalized form of the one given for integer constant expressions. It includes support for the conversion of arithmetic types to floating types.

An address constant is a null pointer, a pointer to an lvalue designating an object of static storage duration, or a pointer to a function designator;

## Commentary

This defines the term address constant. The term scalar constant expression would not be appropriate because arithmetic types are not included in the list. Common implementation practice (also for other languages) is for information on the storage address of objects having static storage duration and the address of the start of a function definition to be included in a program’s image. This C definition of address constant reflects this existing implementation practice.

While objects having static storage duration are represented in a fixed, unique storage location, objects having other storage durations can be allocated storage at different locations every time their lifetime starts; the address of objects having automatic storage duration need not be unique (because of recursive invocations of the function that contains them).

The only context in which an address constant is required is the initializer for an object having a pointer type.

## C90

The C90 Standard did not explicitly state that the null pointer was an address constant, although all known implementations treated it as such.

## C++

The C++ Standard does not include (5.19p4) a null pointer in the list of possible address constant expressions. Although a null pointer value is listed as being a constant-expression (5.19p2). This difference in terminology does not appear to result in any differences.

## Other Languages

Many languages only permit pointers to point at dynamically created objects. Such languages cannot contain address constants.

## Common Implementations

In a hosted environment the relative addresses of objects, with static storage duration, and developer-written function definitions is usually decided by the linker. On program startup an area of storage is allocated to hold the objects having static storage duration. A fixed offset is added to the relative addresses of objects to obtain their actual addresses in the program space. Library functions may be dynamically linked and their actual (possibly virtual) address is not known until they are called during program execution. In this case translators need to generate the machine code needed to ensure this execution-time address fix-up occurs.

In a freestanding environment the actual storage locations (addresses) assigned to objects (with static storage duration) and the machine code representing function definitions are usually known at link-time. For the other cases the complexity of program loading varies from always using a known fixed offset to the full virtual memory handling seen in hosted environments.

1342 It shall be created explicitly using the unary & operator or an integer constant cast to pointer type, or implicitly by the use of an expression of array or function type.

## Commentary

These uses of the unary & operator are also techniques for generating addresses in nonconstant contexts. This list does not include using the value of an object to create an address (even if that object was assigned an address constant earlier in the same translation unit), or the value returned from a function call. Casts of integer constants to pointer types are often required in programs executing in freestanding environments, where it is known that certain addresses are mapped to hardware devices.

## C90

Support for creating an address constant by casting an integer constant to a pointer type is new in C99. However, many C90 implementations supported this usage. It was specified as a future change by the response to DR #145.

## C++

Like C90, the C++ Standard does not specify support for an address constant being created by casting an integer constant to a pointer type.

## Other Languages

Expressions having array or function type are not usually implicitly converted to addresses in other languages. Support for casting integer constants to addresses varies between languages.

## Common Implementations

Many implementations support, as an extension, the casting of address constants to different pointer types as also being address constants.

## Example

```
extern int glob;
int *g_p = (int *)1;
char *g_c = (char *)glob;
```

1343 The array-subscript [] and member-access . and -> operators, the address & and indirection * unary operators, and pointer casts may be used in the creation of an address constant, but the value of an object shall not be accessed by use of these operators.

## Commentary

The array-subscript [] and member-access . and -> operators can all be used to specify particular subobjects within objects.

The operand used as the index in the array-subscript [] operator must be an integer constant expression if the resulting expression is to be an address constant.

The indirection * unary operator would normally be used to access the value of an object. However, when used in combination with the address & operator, the access can be canceled out.
