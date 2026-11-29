
Except where explicitly stated otherwise, for the purposes of this subclause unnamed members of structure and union type do not participate in initialization.

## Unnamed members of initialization including unnamed members

### Commentary

This is explicitly stated otherwise in one other instance and is discussed there. The fact that a member is unnamed suggests the author did not intend any value it might happen to contain to be accessed. Providing a mechanism to specify their initial value has no obvious benefit.

### C90

The C90 Standard wording "All unnamed structure or union members are ignored during initialization." was modified by the response to DR #017q17.

### C++

This requirement is not explicitly specified in the C++ Standard.

Unnamed members of structure objects have indeterminate value even after initialization.

## abstract machine

### Commentary

Many developers are aware of the common implementation practice, if a sufficient number of members are initialized to zero, of zeroing all of the storage occupied by an object having a structure type. This C sentence points out that as far as the abstract machine is concerned unnamed members are not affected by the initializer in a definition.

### C90

This behavior was not explicitly specified in the C90 Standard.

### C++

This behavior is not explicitly specified in the C++ Standard.

### Common Implementations

For objects having an aggregate type and where many members are initialized to zero, many implementations generate machine code to loop over the entire object, setting all bytes to zero; the nonzero values are then individually assigned.

If an object that has automatic storage duration is not initialized explicitly, its value is indeterminate.

object value indeterminate indeterminate value

### Commentary

This is a conceptual indeterminate value, an implementation is not required to create and assign it (when the declaration of such an object is encountered during program execution).

## unsigned char

The behavior resulting from reading the value of an object having an indeterminate value depends on the type of the object. Objects having type unsigned char are guaranteed to contain a representable value (or an object having type array of unsigned char). In this case a read access results in unspecified behavior. The indeterminate value of objects having other types may be a trap representation (accessing an object having such a value results in undefined behavior).

### Other Languages

Some languages (e.g., Perl) implicitly assign a value to all objects before they are explicitly assigned to (in the case of Perl this is the value undef, which evaluates to either 0 or the zero length string). Some languages (e.g., Ada and Extended Pascal) allow the definition of a type to include an initial value that is implicitly assigned to objects defined to have that type.

### Common Implementations

The value of such objects is usually the bit pattern that happened to exist in the storage allocated at the start of its lifetime. This bit pattern may have been created by assigning a value to an object whose lifetime has ended, or the storage may have been occupied by more than one object, or it may have been used to hold housekeeping information. A few implementations zero the storage area, reserved for defined objects, on function entry.

### Example

```
1 { float f=1.234; }
2 { int i; /* i will probably be allocated storage previously occupied by f */ }
```

## 1653 If an object that has static storage duration is not initialized explicitly, then:

### Commentary

In the past many implementations implicitly initialized the storage occupied by objects having static storage duration to all bits zero prior to program startup. This practice is codified in the C Standard here; where the intent of all bits zero, i.e., a value representation of zero, is specified. The issue of initializing objects with static storage duration is discussed elsewhere.

### C++

The C++ Standard specifies a two-stage initialization model. The final result is the same as that specified for C.

![](img/6ea6e31db55f4232776e312caa41a33e_1334_0.png)

Figure 1652.1: Number of object declarations that include an initializer (as a percentage of all corresponding object declarations), either within function definitions (functions that did not contain any object declarations were not included), or within translation units and having internal linkage (while there are a number of ways of counting objects with external linkage, none seemed appropriate and no usage information is given here). Based on this book's benchmark programs.

The memory occupied by any object of static storage duration shall be zero-initialized at program startup before any other initialization takes place. [Note: in some cases, additional initialization is done later. ]

### Other Languages

Most other languages do not treat one kind of uninitialized objects any differently than another kind.

### Coding Guidelines

The behavior described in the following sentences is common developer knowledge. There is no obvious benefit in recommending against making use of it, on the basis that all behavior should be explicit.

- if it has pointer type, it is initialized to a null pointer;

### Commentary

The null pointer is also the only pointer value that is compatible with all pointer types.

- if it has arithmetic type, it is initialized to (positive or unsigned) zero;

### Commentary

Zero is the constant most frequently assigned to an object and the most commonly occurring constant literal in source code. It is the initial value most likely to be chosen by a developer, if one had to be explicitly supplied.

### C90

The distinction between the signedness of zero is not mentioned in the C90 Standard.

### Common Implementations

In most implementations this value is represented by all bits zero for all arithmetic types.

- if it is an aggregate, every member is initialized (recursively) according to these rules;

### Commentary

In the case of array types every element is assigned the same value.

### Common Implementations

Most implementations treat an aggregate that is being implicitly initialized as a single entity. That is, the most efficient way of assigning all bits zero is used.

- if it is a union, the first named member is initialized (recursively) according to these rules.

### Commentary

Having decided to support the initialization of objects having a union type, the specification either had to provide a mechanism for denoting a member to be initialized, or provide a rule to enable readers to deduce the member that will be initialized. The rule that the first named member is initialized fits in with the general English (and perhaps other cultures) convention of starting at the top and working down (rather than starting at the bottom and working up). It is also less likely to cause maintenance problems (since developers tend to add new members at the end of the list of current members).

If the first named member is an aggregate all the members of that aggregate are initialized.

### C90

This case was not called out in the C90 Standard, but was added by the response in DR #016.

### C++

The C++ Standard, 8.5p5, specifies the first data member, not the first named data member.

## 1658 The initializer for a scalar shall be a single expression, optionally enclosed in braces.

### Commentary

Allowing initializers for scalars to be enclosed in braces can simplify the automatic generation of C source code (the generator does not need any knowledge of the type being initialized, it can always output braces). Braces are not optional when a value appears as the right operand of an assignment operator.

### C++

```
If T is a scalar type, then a declaration of the form
T x = { a };
is equivalent to
T x = a;
```

This C++ specification is not the same as the one in C, for instance:

```
struct DR_155 {
    int i;
} s = ( { 1 } ); /* does not affect the conformance status of the program */
// ill-formed
```

> If the conversion cannot be done, the initialization is ill-formed.

While a C++ translator is required to issue a diagnostic for a use of this ill-formed construct, such an occurrence causes undefined behavior in C (the behavior of many C translators is to issue a diagnostic).

### Other Languages

Most languages that support initializers do not allow redundant braces to be used for scalars.

### Coding Guidelines

Initializers for objects having scalar type are rarely enclosed in braces. For this reason they are not discussed further here.

## 1659 The initial value of the object is that of the expression (after conversion);

### Commentary

The conversion is to the type of the object being initialized.

### C90

The C90 wording did not include "(after conversion)". Although all known translators treated initializers just like assignment and performed the conversion.

## 1660 the same type constraints and conversions as for simple assignment apply, taking the type of the scalar to be the unqualified version of its declared type.

### Commentary

The unqualified type needs to be specified because the constraints for simple assignment do not permit an object having a const-qualified type to be assigned a value. A consequence of taking the unqualified type is that initialization does not have exactly the same semantics as simple assignment if the object has a volatile-qualified type.
