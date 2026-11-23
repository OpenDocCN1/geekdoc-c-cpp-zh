```
/* File: HelloWorld.cpp
 * This file is adapted from the example
 * on page 1 of Kernighan and Ritchie's
 * book The C Programming Language.
 */
#include <iostream>
using namespace std;
int main() {
   cout << "hello, world" << endl;
   return 0;
}
```

expected to use. If you are reading this book on your own, you'll need to refer to the documentation that comes with whatever programming environment you're using for C++.

When you get all of these details worked out, you should see the output from the HelloWorld program on a window somewhere on your computer screen. On the Apple Macintosh on which I prepared this book, that window looks like this:

![](bbox=[0.22, 0.49, 0.62, 0.58])

On your computer, the window will probably have a somewhat different appearance and may include additional status messages along with your program's cheery "hello, world" greeting. But the message will be there. And although it may not be true that "everything else is comparatively easy" as Kernighan and Ritchie suggest, you will have achieved a significant milestone.

# ## 1.2 The history of C++

In the early days of computing, programs were written in machine language, which consists of the primitive instructions that can be executed directly by the machine. Programs written in machine language are difficult to understand, mostly because the structure of machine language reflects the design of the hardware rather than the needs of programmers. Worse still, each type of computing hardware has its own