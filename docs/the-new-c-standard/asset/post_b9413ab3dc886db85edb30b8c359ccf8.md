
1295 If an attempt is made to modify the result of an assignment operator or to access it after the next sequence point, the behavior is undefined.

### Commentary

In some cases it is possible to create an lvalue from the result returned by the assignment operator (these invariably involve constructs whose implementation involves the use of temporary storage locations). The order of evaluation of most operands is unspecified and when it is specified, a sequence point also occurs. This C sentence effectively specifies that there is no requirement for implementations to support developer access to these temporary objects.

### C90

This sentence did not appear in the C90 Standard and had to be added to C99 because of a change in the definition of the term lvalue.

### C++

The C++ definition of lvalue is the same as C90, so this wording is not necessary in C++.

### Common Implementations

The temporary storage locations used internally by an implementation are usually allocated within the stack frame of the function invocation that uses them. As such, they will cease to exist when that function returns. These storage locations may also be used to hold temporary results from the evaluation of other operations.

### Coding Guidelines

For this undefined behavior to occur an expression must contain more than one assignment operator. The guideline recommendation dealing with the use of multiple assignment operators in the same expression is therefore applicable. The code that needs to be written to generate this behavior is sufficiently obscure and unlikely to occur that no guideline recommendation is given here.

### Example

```
struct {
    int m[10];
} x, y;

void f(void)
{
    unsigned char uc_1;
    int *p_1 = &(x = y).m[3];

*p_1 = 4;
p_1 = &((x = y).m[uc_1=0, 2]);

/*
 * Result accessed before sequence point, but behavior is unspecified(?)
 * because the object written to is also read from in the same subexpression.
 */
y.m[4] = (*p_1 = &(x = y).m[3]) + *(p_1++);
}
```

## 6.5.16.1 Simple assignment

### Constraints

1296 One of the following shall hold: 40

### Commentary

This list is very similar to that given for the equality operators.

### C++

The C++ Standard does not provide a list of constraints on the operands of any assignment operator (5.17). Clause 12.8 contains the specification that leads the following difference:

> C1.8
>
> The implicitly-declared copy constructor and implicitly-declared copy assignment operator cannot make a copy of a volatile lvalue. For example, the following is valid in ISO C:
>
> struct X { int i; };
> struct X x1, x2;
> volatile struct X x3 = {0};
> x1 = x3; // invalid C++
> x2 = x3; // also invalid C++
>
> Rationale: Several alternatives were debated at length. Changing the parameter to volatile const X& would greatly complicate the generation of efficient code for class objects. Discussion of providing two alternative signatures for these implicitly-defined operations raised unanswered concerns about creating ambiguities and complicating the rules that specify the formation of these operators according to the bases and members.

- the left operand has qualified or unqualified arithmetic type and the right has arithmetic type;

### Commentary

Any arithmetic value can be assigned to any object that has an arithmetic type. Conversions are specified to handle all cases where the two arithmetic types are not the same. This constraint does not prohibit the type of the left operand being const-qualified. However, such an object would not be a modifiable lvalue, and such usage would violate a constraint that applies to all assignment operators.

### C++

> 5.17p3 If the left operand is not of class type, the expression is implicitly converted (clause 4) to the cv-unqualified type of the left operand.

The conversions in clause 4 do not implicitly convert enumerated types to integer types and vice versa.

```
extern int glob;

enum {E1, E2};

void f(void);

glob = E1; /* does not affect the conformance status of the program */
// ill-formed
}
```

### Other Languages

Strongly typed languages sometimes require the names of the types used to declare the operands to be the same. There are usually special rules to cover literal values.

### Common Implementations

Simple assignments of the form x=y; are very common. Some processors (e.g., the Motorola 68000 [1985]) support memory-to-memory copies (no implicit conversions are performed, so both operands must have the same representation). A processor that supports memory-to-memory copies needs to encode two addresses—the source and destination—within the instruction. Such encoding requires a large number of bits (some Motorola 68000 instructions are 13 bytes long). Considering the design of instruction encodings from a more global perspective, there are cost/benefit processor implementation advantages in having fixed-width instructions, and there is often a greater benefit to be had in using the available instruction bits to specify other operations. For these reasons it is very rare to find a modern processor that supports memory to memory operations. On most processors the assignment x=y is implemented as “load value into register, store register contents into object”. Depending on the local source code context, optimizers may be able to reuse the value held in the register.

### Coding Guidelines

The guideline recommendation for binary operators with an operand having an enumeration type is applicable here.

- enumeration constant as right operand

1298 — the left operand has a qualified or unqualified version of a structure or union type compatible with the type of the right;

assignment structure types

### Commentary

Structure/union assignment was introduced in C90; it was not supported in the base document. Structure assignment was first specified in a document listing extensions made to the base document.

base document

Structure assignment can be more efficient than using the memcpy library function. This is because the implementation of memcpy has to assume worst-case alignment and copy byte at a time (some very good implementations do better). The translator knows the alignment of an object having structure type and may be able to copy its contents in larger chunks. It may even be worthwhile to copy an element at a time. Structures sometimes have an array as their only member, which effectively allows arrays to be assigned.

footnote 129

### C++

Clause 13.5.3 deals with this subject, but does not discuss this particular issue.

### Other Languages

It seems to be quite common for the first versions of a language definition to not support structure assignment. Such support is often added in later revisions of language definitions.

### Common Implementations

Copying a structure a member at a time (or even in larger units—e.g., a long’s worth of bits) produces the fastest code, but at the potential cost of a large number of instructions. Generating a loop is often more compact (except for the case of small structures), but runs more slowly because of the housekeeping overhead of controlling a loop (and the backward jump, potentially flushing the instruction cache). Most implementations generate machine code to copy a member at a time for small structure types and looping machine code for larger one. Depending on the method selected by the implementation padding bits, may or may not also be copied.

cache

padding bits

### Coding Guidelines

Use of the assignment operator can result in the object assigned to containing a different sequence of bits than if the memcpy library function had been used. In the former case a call to the memcpy library function may not return zero, while in the latter it will always return zero. The reason for using memcpy is that the equality operators do not support operands having a structure or union type. A strong case can be made for using memcpy to compare two structure objects, other than the (usually) spurious efficiency reason; if new members are added to a structure type, a comparison using memcpy will not have to be modified, while one that checks individual members will need to be updated to reflect the presence of the new member.

equality operators compare
