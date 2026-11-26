This noncompliant code example attempts to allocate a flexible array-like member with a one-element array as the final member. When the structure is instantiated, the size computed for malloc() is modified to account for the actual size of the dynamic array.

```
#include <stdlib.h>

struct flexArrayStruct {
  int num;
  int data[1];
};

void func(size_t array_size) {
  /* Space is allocated for the struct */
  /* struct flexArrayStruct *structP */
  = (struct flexArrayStruct *)
  malloc(sizeof(struct flexArrayStruct)
         + sizeof(int) * (array_size - 1));

  if (structP == NULL) {
    /* Handle malloc failure */
  }

  structP->num = array_size;

  /*
   * Access data[] as if it had been allocated
   * as data[array_size].
   */
  for (size_t i = 0; i < array_size; ++i) {
    structP->data[i] = 1;
  }
}
```

This example has undefined behavior when accessing any element other than the first element of the data array. (See the C Standard, 6.5.6.) Consequently, the compiler can generate code that does not return the expected value when accessing the second element of data.

This approach may be the only alternative for compilers that do not yet implement the standard C syntax.

# ### 3.5.2 Compliant Solution

This compliant solution uses a flexible array member to achieve a dynamically sized structure:

```
#include <stdlib.h>

struct flexArrayStruct {
  int num;
  int data[];
```