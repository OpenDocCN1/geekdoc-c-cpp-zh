+   j. Illegal, as p is not a pointer to a structure.
+   k. (*b) gives the value of a, so this is equivalent to a->a, which is illegal because the structure to which a points has no field which is named a.
+   l. (*b) gives the value of a, so this is equivalent to a->x, which gives the value of the x field of p.
+   m. *b gives the value of a, so this is equivalent to *a, which gives the entire value (both fields) of p.

+   6. a. Copies the values from y into x.
+   b. Illegal, as a is a pointer but y is not.
+   c. Copies the pointer value from b into a.
+   d. Illegal, as a is a pointer but *b is not.
+   e. Copies the values from y into x.

+   8. If the filename exceeds 15 characters (this one does not), it will overflow the memory allocated to hold the string literal. If the initial value of the pathname is ever changed, you must remember to change the literal constant ten also. But the real problem is that it overwrites the string literal, the effects of which are not defined by the Standard. The solution is to declare pathname as an array, not a pointer.

+   9. The array is only as large as needed to hold its initial value, so appending anything to it overflows the memory array, probably overwriting some other variables. The solution is to make the array enough larger than the initial value to hold the longest filename that will be appended to it later. A potential problem is the use of strcat; if this pathname prefix is supposed to be used with several different filenames, appending the next one with strcat will not produce the desired result.

+   10. If the string in filename is longer than nine characters, it will overflow the array. If the length of a pathname has an upper bound, the array should be declared at least that large. Otherwise, the length of the filename can be computed and used to obtain memory dynamically.

# 13.2 Programming Exercises

+   2. This function is probably not terribly useful, as it is nearly as easy to traverse the list on your own as it is to call a general purpose function to do it. On the other hand, the paradigm is valuable enough to justify this exercise. Note that the function still needs to know where the link is in the node structure, so it isn’t all that general after all.

```
/*
 ** Traverse a singly linked list. The callback function will be called for each
 ** node in the list, and it will be passed a pointer to the current node.
 */
#include "node.h"
#include <stdio.h>
```