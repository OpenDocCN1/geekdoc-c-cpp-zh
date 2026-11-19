Specifically, when an object is deallocated, the previous and next elements
of its heap metadata are verified by XORing them with a randomly generated
cookie. The result of the XOR is placed in the high four bits of each pointer.

Metadata of objects allocated in the large region are not verified. Nonetheless
the metadata for those objects are stored separately, and therefore classic attacks
against large objects are not feasible either.

Unless an attacker is capable of reading the cookie that is used to verify heap
metadata, the only option left is to overwrite application-specific data. For this
reason you should try to become familiar with common operations that can be
used during exploitation.

It is clear that the ability of an attacker to place memory objects close to each
other in memory is pretty important to reliably overwrite application-specific data.

To understand better how to control the heap layout, start with a simple
example that illustrates the way objects are allocated and freed. Run this small
application on a test device running iOS:

```
#define DebugBreak() \
do { \
__asm__("mov r0, #20\nmov ip, r0\nsvc 128\nmov r1, #37\nmov ip, r1\nmov r1, \
#2\nmov r2, #1\nsvc 128\n" \
: : "memory","ip","r0","r1","r2"); \
: while (0)
int main(int argc, char *argv[])
{
unsigned long *ptr1, *ptr2, *ptr3, *ptr4;
ptr1 = malloc(24);
ptr2 = malloc(24);
ptr3 = malloc(24);
ptr4 = malloc(24);
memset(ptr1, 0xaa, 24);
memset(ptr2, 0xbb, 24);
memset(ptr3, 0xcc, 24);
DebugBreak();
free(ptr1);
DebugBreak();
free(ptr3);
DebugBreak();
free(ptr2);
DebugBreak();
free(ptr4);
DebugBreak();
}
__autoreleasepool {
return UIApplicationMain(argc, argv, nil, NSStringFromClass
([bookAppDelegate class]));
}
```