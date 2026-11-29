

... except that the operand shall not be of type `bool`.

A C source file containing an instance of the postfix -- operator applied to an operand having type `_Bool` is likely to result in a C++ translator issuing a diagnostic.

1053 Forward references: additive operators (6.5.6), compound assignment (6.5.16.2).

## 6.5.2.5 Compound literals

### C90
Support for compound literals is new in C99.

### C++
Compound literals are new in C99 and are not available in C++.

### Usage
No usage information is provided on compound literals because very little existing source code contains any of them.

### Constraints

1054 The type name shall specify an object type or an array of unknown size, but not a variable length array type.

### Commentary
The type of the compound literal is deduced from the type name, not from the parenthesized list of expressions. Note that here _type name_ refers to a syntactic rule.

The number of elements in the compound literal are required to be known at translation time. This simplifies the handling of their storage requirements.

Compound literals are not usually thought of in terms of scalar types. In those cases where the address of an object is needed simply to fill an argument slot, using an unnamed object may be simpler than defining a dummy variable.

```
extern void glob(int, int, int *);

void f(void)
{
    int loc = (int)(9); /* Surprising? Unusual? Machine generated? */
    double _Complex C = (double _Complex)(2.0 + 1 * 3.0);
    glob(1, 2, &(int){0});
}
```

### Other Languages
Some languages do not require a type name to be given. The type of the parenthesized list of expressions is deduced from the context in which it occurs.

### Example

```
extern int n;
struct incomplete_type;
void f(void)
{
}
```

```
typedef int a[n];
typedef int a_in[];

/* (a.n)(1, 2, 3); */ /* Constraint violation. */
/*
* Number of elements in array deduced from number of
* expressions in the parentheses; same as for initializers.
*/
a_in(4, 5, 6, 7);

(void)(1.3, 4); /* Constraint violation. */
/* (struct incomplete_type){'a', 3}; */ /* Constraint violation. */
}
```

No initializer shall attempt to provide a value for an object not contained within the entire unnamed object specified by the compound literal.

### Commentary
This is the compound literal equivalent of a constraint on initializers for object definitions. The object referred to here is the object being initialized, not other objects declared within the translation unit (or even unnamed object). For instance:

```
void f(int p)
{
struct s_r {
int mem_1,
mem_2;
int mem_3;
};
(int []){ p = 1, /* Constraint: provide a value for p. */
2};
(struct s_r){1, 7,
&(([2])(5, 6)); /* Constraint: provide a value for an anonymous object. */
}
```

### Example

```
struct TAG {
int mem;
};

void f(void)
{
/* More expressions that do not have elements in the array. */
(int [3]){0, 1, 2, 3}; /* Constraint violation. */
(int [3]){0, [4] = 1}; /* Constraint violation. */
(struct TAG){5, 6}; /* Constraint violation. */
}
```

If the compound literal occurs outside the body of a function, the initializer list shall consist of constant expressions.

### Commentary
All objects defined outside the body of a function have static storage duration. The storage for such objects is initialized before program startup, so only consist of constant expressions. This constraint only differs from an equivalent one for initializers by being framed in terms of “occurring outside the body of a function” rather than “an object that has static storage duration.”

### Semantics

1057 A postfix expression that consists of a parenthesized type name followed by a brace-enclosed list of initializers is a compound literal.

### Commentary
This defines the term compound literal. A compound literal differs from an initializer list in that it can occur outside of an object definition. Because their need be no associated type definition, a type name must be specified (for initializers the type is obtained from the type of object being initialized).

### Other Languages
A form of compound literals are supported in some languages (e.g., Ada, Algol 68, CHILL, and Extended Pascal). These languages do not always require a type name to be given. The type of the parenthesized list of expressions is deduced from the context in which it occurs.

### Coding Guidelines
From the coding guideline point of view, the use of compound literals appears fraught with potential pitfalls, including the use of the term compound literal which suggests a literal value, not an unnamed object. However, this construct is new in C99 and there is not yet sufficient experience in their use to know if any specific guideline recommendations might apply to them.

1058 It provides an unnamed object whose value is given by the initializer list.[41]

### Commentary
The difference between this kind of unnamed object and that created by a call to a memory allocation function (e.g., malloc) is that its definition includes a type and it has a storage duration other than allocated (i.e., either static or automatic).

### Other Languages
Some languages treat their equivalent of compound literals as just that, a literal. For instance, like other literals, it is not possible to take their address.

### Common Implementations
In those cases where a translator can deduce that storage need not be allocated for the unnamed object, the as-if rule can be used, and it need not allocate any storage. This situation is likely to occur for compound literals because, unless their address is taken (explicitly using the address of operator, or in the case of an array type implicit conversion to pointer type), they are only assigned a value at one location in the source code. At their point of definition, and use, a translator can generate machine code that operates on their constituent values directly rather than copying them to an unnamed object and operating on that.

### Coding Guidelines
Guideline recommendations applicable to the unnamed object are the same as those that apply to objects having the same storage duration. For instance, the guideline recommendation dealing with assigning the address of objects to pointers.

### Example
The following example not only requires that storage be allocated for the unnamed object created by the compound literal, but that the value it contains be reset on every iteration of the loop.

```
struct s_r {
   int mem;
};

extern void glob(struct s_r *);

void f(void)
{
   struct s_r *p_s_r;

   do
   {
      glob(p_s_r = &((struct s_r){1}));
      /* Instead of writing the above we could have written:
         struct s_r unnamed_s_r = {1};
         glob (p_s_r = &unnamed_s_r);
         which assigns l to the member on every iteration, as
         part of the process of defining the object.
      */
      /* p_s_r->mem++; Increment value held by unnamed object. */
   } while (p_s_r->mem != 10)
}
```

If the type name specifies an array of unknown size, the size is determined by the initializer list as specified in 6.7.8, and the type of the compound literal is that of the completed array type.

### Commentary
This behavior is discussed elsewhere.

### Coding Guidelines
Some of the issues involved in declaring arrays having an unknown size are discussed elsewhere.

Otherwise (when the type name specifies an object type), the type of the compound literal is that specified by the type name.

### Commentary
Presumably this is the declared type of the unnamed object initialized by the initializer list and therefore also its effective type.

In either case, the result is an lvalue.

### Commentary
While the specification for a compound literal meets the requirements needed to be an lvalue, wording elsewhere might be read to imply that the result is not an lvalue. This specification clarifies the behavior.

### Other Languages
Some languages consider their equivalent of compound literals to be just that, literals. For such languages the result is an rvalue.

81) Note that this differs from a cast expression.

### Commentary
A cast operator takes a single scalar value (if necessary any lvalue is converted to its value) as its operand and returns a value as its result.

