![](bbox=[0.02, 0.1, 0.46, 0.47])

# Figure 5.2

(b) Keep the data in the nodes intact. Simply readjust the links such that effectively the order of the nodes changes. This is shown in Figure 5.3.

![](bbox=[0.02, 0.61, 0.46, 0.94])

# Figure 5.3

Instead of links if you look at actual physical addresses stored in the link part you may get a clearer idea about how the links are being readjusted. This is shown in Figure 5.4.

![](bbox=[0.52, 0.21, 0.97, 0.57])

# Figure 5.4

Of the two methods suggested above, the first one is easier to implement, but the second one is likely to be more efficient. This is because if the data part contains an employee record (containing name, age, salary etc.) then to carry out exchange of this record would be inefficient time wise as well as space wise. Instead if we adopt second method, since we are readjusting only the links this would involve only pointers and not the bulky structures representing records.

In this chapter we would implement both the methods to sort a linked list. Here is a program for the first one.

```
/* Program 63 */
#include "alloc.h"
```