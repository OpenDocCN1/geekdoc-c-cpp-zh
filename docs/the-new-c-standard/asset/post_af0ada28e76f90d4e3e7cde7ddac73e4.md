
![](img/6ea6e31db55f4232776e312caa41a33e_638_0.png)

Figure 725.1: Execution-time counts of the number of reads and writes of the same object (declared in block or file scope, i.e., not allocated storage) for a subset of the MediaBench benchmarks; items above the diagonal indicate more writes than reads. Data kindly supplied by Caspi, based on his research.[386]

> > An lvalue (3.10) of a non-function, non-array type T can be converted to an rvalue.

An lvalue having an array type cannot be converted to an rvalue (i.e., the C++ Standard contains no other wording specifying that an array can be converted to an rvalue).

In two cases the C++ Standard specifies that lvalue-to-rvalue conversions are not applied: Clause 5.18p1 left operand of the comma operator and Clause 6.2p1 the expression in an expression statement. In C the values would be discarded in both of these cases, so there is no change in behavior. In the following cases C++ performs a lvalue-to-rvalue conversion (however, the language construct is not relevant to C): Clause 8.2.8p3 Type identification; 5.2.9p4 static cast; 8.5.3p5 References.

### Other Languages

The value that the lvalue is converted into is sometimes called an rvalue in other languages.

### Coding Guidelines

The distinction between lvalue and rvalue and the circumstances in which the former is converted into the latter is something that people learning to write software for the first time often have problems with. But once the underlying concepts are understood, developers know how to distinguish the two contexts. The confusion that developers often get themselves into with pointers is the pointer or the pointed-to object being accessed is a separate issue and is discussed under the indirection operator.

1099 unary * operator

### Usage

Usage information on the number of translation time references, in the source code, is given elsewhere (see Figure 1821.5, Figure 1821.6).

726 If the lvalue has qualified type, the value has the unqualified version of the type of the lvalue;

lvalue value is not qualified

### Commentary

Type qualification only applies to objects, not to values. A pointer value can refer to an object having a qualified type. In this case it is not the pointer value that is qualified.

```
1  extern int glob;
2  extern const int *p_1;
3  extern int * const p_2 = &glob; /* The value of p_2 cannot be modified. */
4
5 void f(void)
{
7    const int loc = 2;
9    p_1 = &loc; /* The value of p_1 can be modified. */
10 }
```

### C++

The value being referred to in C is what C++ calls an *rvalue*.

> If *T* is a *non-class type*, the type of the *rvalue* is the cv-qualified version of *T*. Otherwise, the type of the *rvalue* is *T<sup>(39)</sup>*.

> 49) In C++ class rvalues can have cv-qualified types (because they are objects). This differs from ISO C, in which non-lvalues never have cv-qualified types.

Class values are objects having a structure or union type in C.

### Other Languages

Some languages give string literals their equivalent of a const qualifier, thus making it possible for values to be qualified, as well as have a type.

> otherwise, the value has the type of the lvalue.

### Commentary

Accessing an lvalue’s value does not change its type, even if there are more bits in the object representation than in the value representation. Those values that have an integer type whose rank is less than that of int may be promoted to int or some other type as a result of being the operand of some operator. But values start off with the type of the lvalue from which they were obtained.

### Other Languages

This statement is probably generic to all languages.

> If the lvalue has an incomplete type and does not have array type, the behavior is undefined.

### Commentary

In the case of array types the element type is known, which is the only information needed by a translator (to calculate the offset of the indexed element, given any index value).

> As the standard points out elsewhere, an incomplete type may only be used when the size of an object of that type is not needed.

### C++

> An lvalue (3.10) of a non-function, non-array type *T* can be converted to an *rvalue*. If *T* is an incomplete type, a program that necessitates this conversion is ill-formed.

> An lvalue or *rvalue* of type “array of *N* *T*” or “array of unknown bound of *T*” can be converted to an *rvalue* of type “pointer to *T*.”

The C behavior in this case is undefined; in C++ the conversion is ill-formed and a diagnostic is required.

### Common Implementations

It is very likely that an occurrence of this undefined behavior will be diagnosed by an implementation.

### Coding Guidelines

It may surprise developers to find this case is not a constraint violation, but undefined behavior. While the standard specifies that the behavior is undefined, in this case, it is difficult to see how a translator could do anything other than issue a diagnostic and fail to translate (there are no meaningful semantics to give to such a construct). This is not to say that a low-quality translator will accept a program containing such a construct without issuing a diagnostic. Given the likely translator behavior, no guideline is recommended here.

### Example

A reference to an array degenerates into a pointer to its first element:

```
1. int ar[1];
2. void f(void)
3. {
4. ar[2] = 3;
5. }
```

even though **ar** is incomplete at the time it is indexed. Below is a pointer to an incomplete type:

```
1. struct T *pt, *qt;
2. void g(void)
3. {
4. *pt=*qt;
5. }
```

Information on the members of the structure T is not needed when dealing with pointers to that structure.

729 Except when it is the operand of the *sizeof* operator or the *unary &* operator, or is a string literal used to initialize an array, an expression that has type “array of *type*” is converted to an expression with type “pointer to *type*” that points to the initial element of the array object and is not an lvalue.

### Commentary

If an array was converted to a pointer to its first element when appearing as the operand of the *sizeof* operator, it would be impossible to obtain its size.

A similar conversion occurs in the declaration of parameters having an array type. Almost all the objects having an array type are converted into a pointer to their first element. Thus, complete arrays, unlike structures, cannot be assigned or passed as parameters because an occurrence of the identifier, denoting the array object, is converted to a pointer to the first element of that object.

String literals have type array of **char**, or array of *wchar_t*.

```
int a[10];
a; /* Type pointer to int */
&a; /* Type pointer to array of int */
&a[3]; /* Type pointer to int */
a[3]; /* Type int */
```

This sentence in the C99 Standard has relaxed some of the restrictions that were in the C90 Standard:

```c
1. #include <stdio.h>
2. struct S {
3. int a[2];
4. }
   5        };
   6    struct S WG14_N813(void)
   7    {
   8        struct S x;
   9
  10        x.a[0] = x.a[1] = 1;
  11        return x;
  12    }
  13
  14    int main(void)
  15    {
  16        /*
  17         * The following would have been a constraint violation in C90
  18         * since the expression WG14_N813().a is not an lvalue (in C90 the
  19         * member selection operator is only an lvalue if its left operand
  20         * is an lvalue, and a function call is not an lvalue).
  21         */
  22        printf("Answer is %d\n", WG14_N813().a[0]);
  23    }
  24
```

### C90

> > Except when it is the operand of the **sizeof** operator or the unary **&** operator, or is a character string literal used to initialize an array of character type, or is a wide string literal used to initialize an array with element type compatible with wchar_t, an lvalue that has type “array of type” is converted to an expression that has type “pointer to type” that points to the initial element of the array object and is not an lvalue.

The C90 Standard says “. . . , an lvalue that has type “array of type” is converted . . .”, while the C99 Standard says “. . . , an expression that has type . . .”. It is possible to create a non-lvalue array and in these cases the behavior has changed. In C99 the expression (g?x:y).m1[1] is no longer a constraint violation (C90 footnote 50, “A conditional expression does not yield an lvalue”).

### C++

> > 5.3.3p4 The . . . , array-to-pointer (4.2), . . . standard conversions are not applied to the operand of **sizeof**.

> > 4.2p1 An lvalue or rvalue of type “array of N T” or “array of unknown bound of T” can be converted to an rvalue of type “pointer to T.” The result is a pointer to the first element of the array.

> > 4.2p2 A string literal . . . can be converted . . . This conversion is considered only when there is an explicit appropriate pointer target type, and not when there is a general need to convert from an lvalue to an rvalue.

When there is an explicit appropriate pointer target type? Clause 5.2.1 Subscripting, requires that one of the operands have type pointer to T. A character string literal would thus be converted in this context.

> > 5.1p3 If the left operand is not of class type, the expression is implicitly converted (clause 4) to the cv-unqualified type of the left operand.
