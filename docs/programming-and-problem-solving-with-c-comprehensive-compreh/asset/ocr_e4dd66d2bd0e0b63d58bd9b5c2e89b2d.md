The C++ standard library supplies many manipulators, but for now we look at only five of them: **endl**, **setw**, **fixed**, **showpoint**, and **setprecision**. The **endl**, **fixed**, and **showpoint** manipulators come “for free” when we **#include** the header file **iostream** to perform I/O. The other two manipulators, **setw** and **setprecision**, require that we also **#include** the header file **iomanip**:

```
#include <iostream>
#include <iomanip>
using namespace std;
```

```
cout << setw(5) << someInt;
```

The manipulator **setw**—meaning “set width”—lets us control how many character positions the next data item should occupy when it is output (**setw** is typically used for formatting numbers and strings, rather than **char** data). The argument to **setw** is an integer expression called the **fieldwidth specification**; the group of character positions is called the **field**. The next data item to be output is printed **right-justified** (filled with blanks on the left to fill up the field).

Let's look at an example. Suppose two **int** variables have been assigned values as follows:

```
ans = 33;
num = 7132;
```

Then the following output statements produce the output shown to their right: