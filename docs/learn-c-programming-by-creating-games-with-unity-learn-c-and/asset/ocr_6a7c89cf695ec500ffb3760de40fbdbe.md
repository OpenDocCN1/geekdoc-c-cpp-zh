We then create a new class Bike that inherits form the class In this class, we override the method accelerate using the keyword override so that the speed is just incremented by one.

# NameSpaces

When you create a new script in Unity, it usually includes the following lines at the top of the script automatically.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
```

This code is effectively specifying the location of some classes that you may use in your code, and provides information about what namespace (which is comparable to a folder or directory) a specific class belongs to. This is to avoid any clash or confusion and to ensure that even if a class is declared in two different namespaces, that it is clear as to which class (and namespace) you want to use.

So what is a name space?

Namespaces are containers within which you can declare classes; let’s look at the following example:

```
namespace NameSpace1
{
public class MyClass
{
public static int add(int a, int b)
{
return (a + b);
}
}
}
namespace NameSpace2
{
```