
> > After determining the type of each parameter, any parameter of type “array of T” or “function returning T” is adjusted to be “pointer to T” or “pointer to function returning T,” respectively.

Clause 5.3.1p2 does not say anything about the conversion of the operand of the unary & operator. Given that this operator requires its operand to be an lvalue, not converting an lvalue array to an rvalue in this context would be the expected behavior.

There may be other conversions, or lack of, that are specific to C++ constructs that are not supported in C.

## Other Languages

Implicitly converting an array to a pointer to its first element is unique to C (and C++).

## Common Implementations

Most implementations still follow the C90 behavior. gcc’s support for (g?x:y).m1[1] is a known extension to C90 that is not an extension in C99.

## Coding Guidelines

The implicit conversion of array objects to a pointer to their first element is a great inconvenience in trying to formulate stronger type checking for arrays in C.

Inexperienced, in the C language, developers sometimes equate arrays and pointers much more closely than permitted by this requirement (which applies to uses in expressions, not declarations). For instance, in:

~~~c
file_1.c
1  extern int *a;
~~~

~~~c
file_2.c
1  extern int a[10];
~~~

the two declarations of a are sometimes incorrectly assumed by developers to be compatible. It is difficult to see what guideline recommendation would overcome incorrect developer assumptions (or poor training). If the guideline recommendation specifying a single point of declaration is followed, this problem will not occur.

Unlike the function designator usage, developers are familiar with the fact that objects having an array type are implicitly converted to a pointer to their first element. Whether applying a unary & operator to an operand having an array type provides readers with a helpful visual cue or causes them to wonder about the intent of the author (“what is that redundant operator doing there?”) is not known.

## Example

~~~c
1  static double a[5];
2
3  void f(double b[5])
4  {
5    double (*p)[5] = &a;
6    double **q = &b;    /* This looks suspicious, */
7
8    p = &b;             /* and so does this.      */
9    q = &a;
10 }
~~~

## Commentary

The conversion specified in the previous sentence is implicitly returning the address of the array object. This statement is making it clear what the behavior is in this case (no diagnostic is required). It is a constraint violation to explicitly take the address, using the & operator, of an object declared with the **register** storage class (even although in this case there is no explicit address-of operator).

### C90

This behavior was not explicitly specified in the C90 Standard.

### C++

A **register** specifier has the same semantics as an **auto** specifier together with a hint to the implementation that the object so declared will be heavily used.

Source developed using a C++ translator may contain declarations of array objects that include the **register** storage class. The behavior of programs containing such declarations will be undefined if processed by a C translator.

## Coding Guidelines

Given that all but one uses of an array object defined with register storage class, result in undefined behavior (its appearance as the operand of the **sizeof** operator is defined), there appears to be no reason for specifying this storage class in a declaration. However, the usage is very rare and no guideline recommendation is made.

## A function designator is an expression that has function type.

## Commentary

This defines the term *function designator*, a term that is not commonly used in developer discussions. The phrase *designates a function* is sometimes used.

### C++

This terminology is not used in the C++ Standard.

## Other Languages

Many languages do not treat functions as types. When they occur in an expression, it is because the name of the function is needed in a function call. A few languages do support function types and allow an expression to evaluate to a function type. These languages usually define some technical terminology to describe the occurrence.

Except when it is the operand of the **sizeof** operator (54) or the **unary &** operator, a function designator with type “function returning type” is converted to an expression that has type “pointer to function returning type”.

## Commentary

Using the **unary &** operator with function types is redundant (as it also is for array types), but supporting such usage makes the automatic generation of C source code simpler (by allowing objects having pointer-to-function type to be treated like any other object type). In:

```
1. extern void f(void);
2. void g(void)
3. {
4.     void (*pf)(void) = f;
5.     f();
6.     pf();
7. }
```

the last two occurrences of f are converted to a pointer to the function denoted by the declaration at file scope. In the first case this pointer is assigned to the object pf. In the second case the pointer value is operated on by the () operator, causing the pointed-to function to be called. The definition of g could, equivalently (and more obscurely), have been:

    1  void g(void)
    2  {
    3    void (*pf)(void) = &f;
    4
    5    &f();
    6    (*pf)();
    7  }

### C++

> > *The . . . and function-to-pointer (4.3) standard conversions are not applied to the operand of **sizeof**.* — 5.3.3p4

> > *The result of the unary & operator is a pointer to its operand. The operand shall be an lvalue or a qualified-id. In the first case, if the type of the expression is “T,” the type of the result is “pointer to T.”* — 5.3.1p2

While this clause does not say anything about the conversion of the operand of the unary & operator, given that this operator returns a result whose type is “pointer to T”, not converting it prior to the operator being applied would be the expected behavior. What are the function-to-pointer standard conversions?

> > *An lvalue of function type T can be converted to an rvalue of type “pointer to T.”* — 4.3p1

> > *Whenever an lvalue expression appears as an operand of an operator that expects an rvalue for that operand, . . . or function-to-pointer (4.3) standard conversions are applied to convert the expression to an rvalue.* — 5p8

In what contexts does an operator expect an rvalue that will cause a function-to-pointer standard conversion?

> > *For an ordinary function call, the postfix expression shall be either an lvalue that refers to a function (in which case the function-to-pointer standard conversion (4.3) is suppressed on the postfix expression), or it shall have pointer to function type.* — 5.2.2p1

The suppression of the function-to-pointer conversion is a difference in specification from C, but the final behavior is the same.

> > *If either the second or the third operand has type (possibly cv-qualified) **void**, then the . . . and function-to-pointer (4.3) standard conversions are performed on the second and third operands.* — 5.16p2

> > *If the left operand is not of class type, the expression is implicitly converted (clause 4) to the cv-unqualified type of the left operand.* — 5.17p3

> > *After determining the type of each parameter, any parameter of type “array of T” or “function returning T” is adjusted to be “pointer to T” or “pointer to function returning T,” respectively.* — 8.3.5p3

This appears to cover all cases.

## Other Languages

Those languages that support function types provide a variety of different mechanisms for indicating that the address of a function is being taken. Many of them do not contain an address-of operator, but do have an implicit conversion based on the types of the operands in the assignment.

## Common Implementations

Most implementations generate code to call the function directly (an operation almost universally supported by host processors), not to load its address and indirectly call it.

## Coding Guidelines

The fact that a function designator is implicitly converted to a pointer-to-function type is not well-known to developers. From the practical point of view, this level of detail is unlikely to be of interest to them. Using the unary & operator allows developers to make their intentions explicit. The address is being taken and the parentheses have not been omitted by accident. Use of this operator may be redundant from the translators point of view, but from the readers point of view, it can be a useful cue to intent. In:

```
int f(void)
{ /* ... */ }
void g(void)
{
    if (f())
    /* f */ /* Very suspicious. */
    ;
    if (f())
    ;
    if (f() != 0) /* but the intent is clear. */
    ;
}
```

## Cg 732.1

When the address of a function is assigned or compared against another value, the address-of operator shall be applied to the function designator.

## Example

In the following, all the function calls are equivalent:

```
void f(void);
void g(void)
{
    f();
    (f());
    (*f)();
    (***f)();
    (********f)();
    (f)();
}
```

they all cause the function f to be called.
