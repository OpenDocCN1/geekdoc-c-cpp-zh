
A function designator can appear as the operand of the address-of operator. However, taking the address of a function is redundant. This issue is discussed elsewhere. Likewise for objects having an array type.

## Example

In the following it is not possible to take the address of a or any of its elements.

```
register int a[3];
```

In fact this object is virtually useless (the identifier a can appear as the operand to the sizeof operator). If all allocated memory is not permitted (we know the memory requirements of the following on program startup):

```
extern int *p;
void init(void)
{
    static int p_obj[20];
    p = &p_obj;
}
```

This provides pointers to objects, but hides those objects within a block scope. There is no pointer/identifier aliasing problem.

The operand of the unary * operator shall have pointer type.

## Commentary

Depending on the context in which it occurs, there may be restrictions on the pointed-to type (because of the type of the result).

## C++

> The unary * operator performs indirection: the expression to which it is applied shall be a pointer to an object type, or a pointer to a function type . .

C++ does not permit the unary * operator to be applied to an operand having a pointer to void type.

```
void *g_ptr;
void f(void)
{
    &g_ptr; /* DR #012 */
    // DR #232
}
```

## Other Languages

In some languages indirection is a postfix operator; for instance, Pascal uses the token ^ as a postfix operator.

## Semantics

The unary & operator yields the address of its operand.

## Commentary

For operands with static storage duration, the value of the address operator may be a constant (objects having an array type also need to be indexed with a constant expression). There is no requirement that the address of an object be the same between different executions of the same program image (for objects with static storage duration) or different executions of the same function (for objects with automatic storage duration).

All external function references are resolved during translation phase 8. Any identifier denoting a function definition will have been resolved.

The C99 Standard refers to this as the _address-of_ operator.

## C90

This sentence is new in C99 and summarizes what the unary & operator does.

## C++

Like C90, the C++ Standard specifies a pointer to its operand (5.3.1p1). But later on (5.3.1p2) goes on to say:

> > In particular, the address of an object of type "cv T" is "pointer to cv T", with the same cv-qualifiers."

## Other Languages

Many languages do not contain an address-of operator. Fortran 95 has an address assignment operator, =>. The left operand is assigned the address of the right operand.

## Common Implementations

Early versions of K&R C treated p=&x as being equivalent to p=x.[734]

In the case of constant addresses the value used in the program image is often calculated at link-time. For objects with automatic storage duration, their address is usually calculated by adding a known, at translation time, value (the offset of an object within its local storage area) to the value of the frame pointer for that function invocation. Addresses of elements, or members, of objects can be calculated using the base address of the object plus the offset of the corresponding subobject.

Having an object appear as the operand of the address-of operator causes many implementations to play safe and not attempt to perform some optimizations on that object. For instance, without sophisticated pointer analysis, it is not possible to know which object a pointer dereference will access. (Implementations often assume all objects that have had their address taken are possible candidates, others might use information on the pointed-to-type to attempt to reduce the set of possible accessed objects.) This often results in no attempt being made to keep the values of such objects in registers.

Implementations' representation of addresses is discussed elsewhere.

## 1091 If the operand has type "type", the result has type "pointer to type".

## Commentary

Although developers often refer to the address returned by the address-of operator, C does not have an _address_ type.

## 1092 If the operand is the result of a unary * operator, neither that operator nor the & operator is evaluated and the result is as if both were omitted, except that the constraints on the operators still apply and the result is not an lvalue.

## Commentary

The only effect of the operator pair &* is to remove any lvalueness from the underlying operand. The combination &* returns an lvalue if its operand is an lvalue. This specification is consistent with the behavior of the last operator applied controlling lvalue-ness. This case was added in C99 to cover a number of existing coding idioms; for instance:

```
1 #include <stddef.h>.
```

```
void DR_076(void)
{
    int *n = NULL;
    int *p;

/*
 * The following case is most likely to occur when the
 * expression *n is a macro argument, or body of a macro.
 */
    p = &n;
/* ... */
}
```

C90 The responses to DR #012, DR #076, and DR #106 specified that the above constructs were constraint violations. However, no C90 implementations known to your author diagnosed occurrences of these constructs.

## C++

This behavior is not specified in C++. Given that either operator could be overloaded by the developer to have a different meaning, such a specification would be out of place.

At the time of this writing a response to C++ DR #232 is being drafted (a note from the Oct 2003 WG21 meeting says: “We agreed that the approach in the standard seems okay: p = 0; *p; is not inherently an error. An lvalue-to-value conversion would give it undefined behavior.”).

```
void DR_232(void)
{
    int *loc = 0;

    if (&*loc == 0)    /* no dereference of a null pointer, defined behavior */
        ;              // probably not a dereference of a null pointer.
    ;

    &*loc = 0;    /* not an lvalue in C */
    // how should an implementation interpret the phrase must not (5.3.1p1)?
}
```

## Common Implementations

Some C90 implementations did not optimize the operator pair &* into a no-op. In these implementations the behavior of the unary * operator was not altered by the subsequent address-of operator. C99 implementations are required to optimize away the operator pair &*.

Similarly, if the operand is the result of a [] operator, neither the & operator nor the unary * that is implied by the [] is evaluated and the result is as if the & operator were removed and the [] operator were changed to a * operator.

## Commentary

This case was added in C99 to cover a number of coding idioms; for instance:

```
void DR_076(void)
{
    int a[10];
    int *p;

/*
 * It is possible to point one past the end of an object.
 * For instance, we might want to loop over an object, using
 * this one past the end value. Given the equivalence that
 * applies to the subscript operator the operand of & in
 * following case is the result of a unary * operator.
 */
 p = &a[10];
 for (p = &a[0]; p < &a[10]; p++)
     /* ... */
}
```

## C90

This requirement was not explicitly specified in the C90 Standard. It was the subject of a DR #076 that was closed by adding this wording to the C99 Standard.

## C++

This behavior is not specified in C++. Given that either operator could be overloaded by the developer to have a different meaning, such a specification would be out of place. The response to C++ DR #232 may specify the behavior for this case.

## Common Implementations

This requirement describes how all known C90 implementations behave.

## Coding Guidelines

The expression &a[index], in the visible source code, could imply

- a lack of knowledge of C semantics (why wasn't a+index written?),
- that the developer is trying to make the intent explicit, and
- that the developer is adhering to a coding standard that recommends against the use of pointer arithmetic—the authors of such standards often view (a+index) as pointer arithmetic, but a[index] as an array index (the equivalence between these two forms being lost on them).

## 1094 Otherwise, the result is a pointer to the object or function designated by its operand.

## Commentary

There is no difference between the use of objects having a pointer type and using the address-of operator. For instance, the result of the address-of operator could be assigned to an object having the appropriate pointer type, and that object used interchangeably with the value assigned to it.

## Common Implementations

In most implementations a pointer refers to the actual address of an object or function.

## 1095 The unary * operator denotes indirection.

## Commentary

The terms indirection and dereference are both commonly used by developers.

## C++

> The unary * operator performs indirection.
