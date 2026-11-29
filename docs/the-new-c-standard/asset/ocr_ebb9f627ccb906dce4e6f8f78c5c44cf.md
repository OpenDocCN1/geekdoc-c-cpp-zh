Many processors have span-dependent load and store instructions. That is, a short-form (measured in number of bytes) that can only load (or store) from/to storage locations whose address has a small offset relative to a base address, while a long-form supports larger offsets. When storage usage needs to be minimized, it may be possible to use a short-form instruction to access storage locations in the function image. The usual technique used is to reserve storage for objects after an unconditional branch instruction, which is accessed by the instructions close (within the range supported by the short-form instruction) to those locations.[1193]

# Coding Guidelines

While implementations might be required to allocate objects outside of a function image, developers have been known to write code to store values in a program image. In those few cases where values are stored in this way, the developers involved are very aware of what they are doing. A guideline recommendation serves no purpose.

# Example

The following is one possible method that might be used to store data in a program image.

```
```c
#include <stdio.h>

extern int always_zero = 0;
static int *code_ptr;

void f(void)
{
/*
 * No static object declarations in this function ;-)
 */
if (always_zero == 1) /* create some dead code */
{
/*
 * Pad out with enough code to create storage for an int.
 * A smart optimizer is the last thing we need here.
 */
always_zero++;
always_zero++;
}

(*code_ptr)++;
printf("This function has been called %d times.\n", *code_ptr);
}

void init(void)
{
/*
 * The value 16 is the offset of the dead code from the start of the
 * function. Change to suit your local instruction sizes (this works
 * for gcc on an Intel x86). We also need to make sure that the
 * pointer to int is correctly aligned. A reliable guess is that
 * the alignment is a multiple of the object size.
 */
code_ptr=(int *)(((int)(char *)f) + 16) & ~(sizeof(int)-1));
*code_ptr=0;
}

int main(void)
{
init();
for (int index=0; index < 10; index++)
f();
}
```
```