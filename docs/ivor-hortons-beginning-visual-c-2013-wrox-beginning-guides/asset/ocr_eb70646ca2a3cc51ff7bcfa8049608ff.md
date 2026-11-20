# Multiple Namespaces

A real-world program is likely to involve multiple namespaces. You can have multiple declarations of a namespace with a given name, and the contents of all namespace blocks with the same name are within the same namespace. For example, you might have a program file with two namespaces:

```
namespace sortStuff
{
// Everything in here is within sortStuff namespace
}

namespace calculateStuff
{
// Everything in here is within calculateStuff namespace
// To refer to names from sortStuff they must be qualified
}

namespace sortStuff
{
// This is a continuation of the namespace sortStuff
// so from here you can refer to names in the first sortStuff namespace
// without qualifying them
}
```

A second declaration of a namespace with a given name is a continuation of the first, so you can reference names in the first namespace block from the second without qualifying them. They are all in the same namespace. Of course, you would not organize a source file in this way deliberately, but it can arise quite naturally with header files. For example, you might have something like this:

```
#include <iostream>   // Contents are in namespace std
#include "myheader.h" // Contents are in namespace myStuff
#include <string>     // Contents are in namespace std
// and so on...
```

Here, iostream and string are standard library headers, and myheader.h represents a header file that contains our program code. You have a situation with the namespaces that is an exact parallel of the previous illustration.

This has given you a basic idea of how namespaces work. There is a lot more to namespaces than I have discussed here, but if you grasp this bit, you should be able to find out more about it when you need to without difficulty.

# SUMMARY

This chapter covered the basics of computation. You have learned about all the fundamental types of data provided for in the language, and all the operators that manipulate these types directly.

Although I have discussed all the fundamental types, don't be misled into thinking that's all there is. There are more complex types based on the basic set, as you'll see, and eventually you will be creating original types of your own.