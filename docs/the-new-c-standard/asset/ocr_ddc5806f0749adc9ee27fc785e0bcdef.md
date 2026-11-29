Library functions may be dynamically linked and their actual (possibly virtual) address is not known until they are called during program execution. In this case translators need to generate the machine code needed to ensure this execution-time address fix-up occurs.

In a freestanding environment the actual storage locations (addresses) assigned to objects (with static storage duration) and the machine code representing function definitions are usually known at link-time. For the other cases the complexity of program loading varies from always using a known fixed offset to the full virtual memory handling seen in hosted environments.

1342 It shall be created explicitly using the unary & operator or an integer constant cast to pointer type, or implicitly by the use of an expression of array or function type.

# Commentary

These uses of the unary & operator are also techniques for generating addresses in nonconstant contexts. This list does not include using the value of an object to create an address (even if that object was assigned an address constant earlier in the same translation unit), or the value returned from a function call. Casts of integer constants to pointer types are often required in programs executing in freestanding environments, where it is known that certain addresses are mapped to hardware devices.

# C90

Support for creating an address constant by casting an integer constant to a pointer type is new in C99. However, many C90 implementations supported this usage. It was specified as a future change by the response to DR #145.

# C++

Like C90, the C++ Standard does not specify support for an address constant being created by casting an integer constant to a pointer type.

# Other Languages

Expressions having array or function type are not usually implicitly converted to addresses in other languages. Support for casting integer constants to addresses varies between languages.

# Common Implementations

Many implementations support, as an extension, the casting of address constants to different pointer types as also being address constants.

# Example

```
extern int glob;
int *g_p = (int *)1;
char *g_c = (char *)glob;
```

1343 The array-subscript [] and member-access . and -> operators, the address & and indirection * unary operators, and pointer casts may be used in the creation of an address constant, but the value of an object shall not be accessed by use of these operators.

# Commentary

The array-subscript [] and member-access . and -> operators can all be used to specify particular subobjects within objects.

The operand used as the index in the array-subscript [] operator must be an integer constant expression if the resulting expression is to be an address constant.

The indirection * unary operator would normally be used to access the value of an object. However, when used in combination with the address & operator, the access can be canceled out.