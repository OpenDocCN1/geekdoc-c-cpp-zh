
### Commentary

The ISO/IEC 2382-II Standard deals with mathematical and logical operations but is not referenced by the C Standard. It is not known if there are any incompatibilities between this document and ISO 31-11.

## 3.1

### access

(execution-time action) to read or modify the value of an object

### Commentary

While the behavior for most kinds of access are simple and easy to deduce, this innocent looking definition hides several dark corners. For instance, does an expression that multiplies an object by 1 modify that object? Yes. Does accessing a bit-field that shares a storage unit with another bit-field also cause an access to that other bit-field? WG14 are looking into creating a more rigorous specification of what it means to access an object. A Technical Report may be published in due course (it will take at least two years). At the time of this writing WG14 has decided to wait until the various dark corners have been more fully investigated and the issues resolved and documented before making a decision on the form of publication.

The term reference is also applied to objects. The distinction between the two terms is that programs reference objects but access their values. An unevaluated expression may contain references to objects, but it never accesses them. The term designate an object is used in the standard. This term can involve a reference, an access, or both, or neither. In the following:

```
1 int *p = 0;
2 (*&*p);
```

the lvalue (*&*p) both accesses and references an object, namely the pointer object p, but it does not designate any object. The term designate also focuses attention on a particular object under discussion. For instance, in the expression a[n] there are the references a, n, and a[n]; the expression may or may not access any or all of a, n, and a[n]. But the discussion is likely to refer to the object designated by a[n], not its component parts.

### C++

In C++ the term access is used primarily in the sense of accessibility; that is, the semantic rules dealing with when identifiers declared in different classes and namespaces can be referred to. The C++ Standard has a complete clause (Clause 11, Member access control) dealing with this issue. While the C++ Standard also uses access in the C sense (e.g., in 1.8p1), this is not the primary usage.

### Common Implementations

Many of these corner cases involve potential optimizations that translator vendors might like to perform. Some translators containing nontrivial optimizers provide options, selectable by developers, that control the degree to which optimizations are attempted. Optimizations that can change the behavior of a construct (from one choice of undefined, or unspecified behavior to another one) are usually only enabled at the higher, try harder levels of optimization.

### Example

```c
1 int f(int param)
2 {
3   struct {  volatile unsigned int mem1:2;
4                 unsigned int mem2:4;
5         volatile unsigned int mem3:6;
6                 unsigned int mem4:1;
7   } mmap;
9    return mmap.mem2 += param;
10 }
11 }
```

the member mem2 may be placed in the same storage unit as mem1 and/or mem3. If the processor does not have bit-field extraction instructions, it will be necessary to generate code to load one or more bytes to obtain the value of mem2. If the member mem1 is contained in one of those bytes, does an access of mem2 also constitute an access to mem1?

Another issue is the number of accesses to a bit-field. Obtaining the value of mem3 requires a single, read, access. But how many accesses are needed to modify mem3? One to read the value, which is modified; a store back into mem2 may require another read (to obtain the value of the other members stored in the same storage unit; perhaps mem4 in the preceding example); the modified value of mem3 is inserted into the bit pattern read and the combined value written back into the storage unit. An alternative implementation may hang on to the value of mem4 so that the second read access is not needed.

36 NOTE 1 Where only one of these two actions is meant, “read” or “modify” is used.

37 NOTE 2 “Modify” includes the case where the new value being stored is the same as the previous value.

modify includes cases

### Commentary

This specification only needs to be followed exactly when there is more than one access between sequence points, or for objects declared with the volatile storage class. As far as the developer is concerned, a modification occurs. As long as the implementation delivers the expected result, it is free to do whatever it likes.

### Example

```c
1  extern int glob;
2  extern volatile int reg;
3
4  void g(void)
5  {
6      reg += 1; /* Value of reg looks as if it is unchanged, but because
7                 * it is volatile qualified an access to the object is
8                 * required. This access may cause its value to change.
9                 */
10
11      /* The following cannot be optimized to a single assignment.
12       */
13      reg=glob;
14      reg=glob;
15
16      glob += 0; /* Value of glob unchanged but it is still modified. */
17      /*
18       * glob modified twice between sequence points -> undefined behavior
19       */
20      glob = (glob += 0) + 4;
21  }
22 }
```

38 NOTE 3 Expressions that are not evaluated do not access objects.

### Commentary

The term not evaluated here means not required to be evaluated by the standard. Implementations do not have complete freedom to decide what not to evaluate. Reasons why an expression may not be evaluated

- being part of a statement which is not executed,
- being part of a subexpression whose evaluation is conditional on other subexpressions within a full expression, and
- being an operand of the `sizeof` operator.

If an implementation can deduce that the evaluation of an expression causes no side-effects, it can use the as-if rule to optimize away the generation of machine code (to evaluate the expression).

### Common Implementations

The inverse of this rule is one area where translators that perform optimizations have to be careful. In:

```
a = b + c;
```

b and c are accessed to obtain their values for the + operator. An optimizer might, for instance, deduce that their sum had already been calculated and is still available in a register. However, using the value held in that register is only possible if it can be shown that not accessing b and c will not change the behavior of the program. If either were declared with the volatile qualifier, for instance, such an optimization could not be performed.

### Coding Guidelines

Accessing an object only becomes important if there are side effects associated with that access; for instance, if the object is declared with the `volatile` qualifier. This issue is covered by guideline recommendations discussed elsewhere.

### Example

```c
extern int i, j;
extern volatile int k;

void f(void)
{
/*
 * Side effect of access to k occurs if the left operand
 * of the && operator evaluates to nonzero.
 */
if ((i == 2) && (j == k))
    /* ... */
/*
 * In the following expression k appears to be read twice.
 * Only one of the subexpressions will ever be evaluated.
 * There is no unspecified or undefined behavior.
 */
i = (j < 3 ? (k = j) : (j - k));
}
```

alignment requirement that objects of a particular type be located on storage boundaries with addresses that are particular multiples of a byte address

### Commentary

In an ideal world there would be no alignment requirements. In practice the designers of some processors have placed restrictions on the fetching of variously sized objects from storage. The underlying reason for these restrictions is to simplify (reduce cost) and improve the performance of the processor. Some processors do not have alignment requirements, but may access storage more quickly if the object is aligned on a particular address boundary.

The requirement that a pointer to an object behave the same as a pointer to an array of that object's type forces the requirement that sizeof(T) be a multiple of the alignment of T. If two objects, having different types, have the same alignment requirements then their addresses will be located on the same multiple of a byte address. Objects of character type have the least restrictive alignment requirements, compared to objects of other types. Alignment and padding are also behind the assumptions that need to be made for the common initial sequence concept to work.

The extent to which alignment causes implementation-defined or undefined behavior is called out for each applicable construct. Various issues relating to alignment were the subject of DR #074.

### C++

> Object types have alignment requirements (3.9.1, 3.9.2). The alignment of a complete object type is an implementation-defined integer value representing a number of bytes; an object is allocated at an address that meets the alignment requirements of its object type.

There is no requirement on a C implementation to document its alignment requirements.

### Other Languages

Most languages hide such details from their users.

### Common Implementations

Alignment is a very important issue for implementations. Internally it usually involves trade-offs between storage and runtime efficiency. Externally it is necessary to deal with parameter passing interfaces and potentially the layout of structure members. The C language is fortunate in that many system interfaces are specified in terms of C. This means that other languages have to interface to its way of doing things, not the other way around.

Optimal code generation for modern processors requires implementations to consider alignment issues associated with cache lines. Techniques for finding and using the optimal memory alignment for the objects used in a program are an active research area.[823]

The Motorola 56000[997] allows its modulo arithmetic mode to be applied to pointer arithmetic operations (used to efficiently implement a circular buffer; the wraparound effectively built into the access instruction). The one requirement is that the storage be aligned on an address boundary that is a power of two greater than or equal to the buffer size. So an array of 10 characters needs to be placed on a 16-byte boundary, while an array of 100 characters would need to be an 128-byte boundary (assuming they are to be treated as circular buffers). Translators for such processors often provide an additional type specifier to enable developers to indicate this usage.

The Intel XSCALE architecture[639] has data cache lines that start on a 32-byte address boundary. Arranging for aggregate objects, particularly arrays, to have such an alignment will help minimize the number of stalls while the processor waits for data, and it also enables optimal use of the prefetch instruction. The Intel x86 architecture has no alignment requirement, but can load multibyte objects more quickly if appropriately aligned. RISC processors tend to have strict alignment requirements, often requiring that scalar objects be aligned on a byte boundary that is a multiple of their size.

Does the storage class or name space of an identifier affect its alignment?

Many implementations make no attempt to save storage, for objects having static storage duration, by packing them close together. It is often simpler to give them all the same, worst-case, alignment. For hosted
