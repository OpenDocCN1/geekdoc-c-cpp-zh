
## Appendix B Aliasing

We have already presented examples of casting a void * pointer to another pointer type, and casting another pointer type to void *.

One common kind of pointer cast is guaranteed safe: casting the value returned by malloc and related functions (see Section 15.3 [Dynamic Memory Allocation], page 76). It is safe because these functions do not save the pointer anywhere else; the only way the program will access the newly allocated memory is via the pointer just returned.

In fact, C allows casting any pointer type to any other pointer type. Using this to access the same place in memory using two different data types is called aliasing.

Aliasing is necessary in some programs that do sophisticated memory management, such as GNU Emacs, but most C programs don't need to do aliasing. When it isn't needed, stay away from it! To do aliasing correctly requires following the rules stated below. Otherwise, the aliasing may result in malfunctions when the program runs.

The rest of this appendix explains the pitfalls and rules of aliasing.

### B.1 Aliasing and Alignment

In order for a type-converted pointer to be valid, it must have the alignment that the new pointer type requires. For instance, on most computers, int has alignment 4; the address of an int must be a multiple of 4. However, char has alignment 1, so the address of a char is usually not a multiple of 4. Taking the address of such a char and casting it to int * probably results in an invalid pointer. Trying to dereference it may cause a SIGBUS signal, depending on the platform in use (see Appendix E [Signals], page 223).

```
foo ()
{
  char i[4];
  int *p = (int *) &i[1]; /* Misaligned pointer! */
  return *p;              /* Crash! */
}
```

This requirement is never a problem when casting the return value of malloc because that function always returns a pointer with as much alignment as any type can require.

### B.2 Aliasing and Length

When converting a pointer to a different pointer type, make sure the object it really points to is at least as long as the target of the converted pointer. For instance, suppose p has type int * and its cast as follows:

```
int *p;
struct
{
  double d, e, f;
} foo;
struct foo *q = (struct foo *)p;
q->f = 5.14159;
```

the value q->f will run past the end of the int that p points to. If p was initialized to the start of an array of type int[6], the object is long enough for three doubles. But if p points to something shorter, q->f will run on beyond the end of that, overwriting some other data. Storing that will garble that other data. Or it could extend past the end of memory space and cause a SIGSEGV signal (see Appendix E [Signals], page 223).

### B.3 Type Rules for Aliasing

C code that converts a pointer to a different pointer type can use the pointers to access the same memory locations with two different data types. If the same address is accessed with different types in a single control thread, optimization can make the code do surprising things (in effect, make it malfunction).

Here's a concrete example where aliasing that can change the code's behavior when it is optimized. We assume that float is 4 bytes long, like int, and so is every pointer. Thus, the structures struct a and struct b are both 8 bytes.

```
#include <stdio.h>
struct a { int size; char *data; };
struct b { float size; char *data; };

void sub (struct a *p, struct b *q)
{
  int x;
  p->size = 0;
  q->size = 1;
  x = p->size;
  printf("%d\n", x);
  printf("p->size =%d\n", (int)p->size);
  printf("q->size =%d\n", (int)q->size);
}

int main(void)
{
  struct a foo;
  struct a *p = &foo;
  struct b *q = (struct b *) &foo;

  sub (p, q);
}
```

This code works as intended when compiled without optimization. All the operations are carried out sequentially as written. The code sets x to p->size, but what it actually gets is the bits of the floating point number 1, as type int.

However, when optimizing, the compiler is allowed to assume (mistakenly, here) that q does not point to the same storage as p, because their data types are not allowed to alias.

From this assumption, the compiler can deduce (falsely, here) that the assignment into `q->size` has no effect on the value of `p->size`, which must therefore still be 0. Thus, x will be set to 0.

GNU C, following the C standard, defines this optimization as legitimate. Code that misbehaves when optimized following these rules is, by definition, incorrect C code.

The rules for storage aliasing in C are based on the two data types: the type of the object, and the type it is accessed through. The rules permit accessing part of a storage object of type t using only these types:

- *t*.
- *A type compatible with t.* See Chapter 23 [Compatible Types], page 153.
- *A signed or unsigned version of one of the above.*
- *A qualified version of one of the above.* See Chapter 21 [Type Qualifiers], page 127.
- *An array, structure (see Chapter 15 [Structures], page 74), or union type (Unions) that contains one of the above, either directly as a field or through multiple levels of fields. If t is double, this would include `struct s { union { double d[2]; int i[4]; } u; int i; };` because there’s a `double` inside it somewhere.*
- *A character type.*

What do these rules say about the example in this subsection?

For `foo.size` (equivalently, `a->size`), t is `int`. The type `float` is not allowed as an aliasing type by those rules, so `b->size` is not supposed to alias with elements of p. Based on that assumption, GNU C makes a permitted optimization that was not, in this case, consistent with what the programmer intended the program to do.

Whether GCC actually performs type-based aliasing analysis depends on the details of the code. GCC has other ways to determine (in some cases) whether objects alias, and if it gets a reliable answer that way, it won’t fall back on type-based heuristics.

The importance of knowing the type-based aliasing rules is not so as to ensure that the optimization is done where it would be safe, but so as to ensure it is not done in a way that would break the program. You can turn off type-based aliasing analysis by giving GCC the option `-fno-strict-aliasing`.

## Appendix C Digraphs

C accepts aliases for certain characters. Apparently in the 1990s some computer systems had trouble inputting these characters, or trouble displaying them. These digraphs almost never appear in C programs nowadays, but we mention them for completeness.

- `'<:'` An alias for `'['`.
- `':>'` An alias for `']'`.
- `'<%'` An alias for `'{'`.
- `'%>'` An alias for `'}'`.
- `'%:'` An alias for `'#'`, used for preprocessing directives (see Section 26.2 [Directives], page 159) and macros (see Section 26.5 [Macros], page 166).

## Appendix D Attributes in Declarations

You can specify certain additional requirements in a declaration, to get fine-grained control over code generation, and helpful informational messages during compilation. We use a few attributes in code examples throughout this manual, including

### aligned

The aligned attribute specifies a minimum alignment for a variable or structure field, measured in bytes:

```
int foo __attribute__ ((aligned (8))) = 0;
```

This directs GNU C to allocate foo at an address that is a multiple of 8 bytes. However, you can't force an alignment bigger than the computer's maximum meaningful alignment.

### packed

The packed attribute specifies to compact the fields of a structure by not leaving gaps between fields. For example,

```
struct __attribute__ ((packed)) bar
{
  char a;
  int b;
};
```

allocates the integer field b at byte 1 in the structure, immediately after the character field a. The packed structure is just 5 bytes long (assuming int is 4 bytes) and its alignment is 1, that of char.

### deprecated

Applicable to both variables and functions, the deprecated attribute tells the compiler to issue a warning if the variable or function is ever used in the source file.

```
int old_foo __attribute__ ((deprecated));
```

```
int old_quux () __attribute__ ((deprecated));
```

### __noinline__

The __noinline__ attribute, in a function's declaration or definition, specifies never to inline calls to that function. All calls to that function, in a compilation unit where it has this attribute, will be compiled to invoke the separately compiled function. See Section 22.7.4 [Inline Function Definitions], page 148.

### __noclone__

The __noclone__ attribute, in a function's declaration or definition, specifies never to clone that function. Thus, there will be only one compiled version of the function. See Section 19.14.2 [Label Value Caveats], page 117, for more information about cloning.

### always_inline

The always_inline attribute, in a function's declaration or definition, specifies to inline all calls to that function (unless something about the function makes inlining impossible). This applies to all calls to that function in a compilation unit where it has this attribute. See Section 22.7.4 [Inline Function Definitions], page 148.
