A namespace is declared like a class. However, we replace the keyword class with namespace. This assigns the identifier following the keyword to being a new namespace. A new namespace gives us a way to categorize our new classes under a group identified in this case as MyNameSpace.

Inside the namespace, we can add in a new class with its own functions. Adding a class to the namespace should be pretty obvious.

```
namespace MyNameSpace
{
    public class MyClass
    {
    }
}
```

However, to make the class available to anyone who wants to use the class in the namespace, we need to make it public. Within the class in the namespace, we’ll add in a function to make this example complete.

```
namespace MyNameSpace
{
    public class MyClass
    {
        public void MyFunction()
        {
            print("hello from MyNameSpace");//oops?
        }
    }
}
```

If we try to use print inside of the new MyFunction code block, we’ll get the following error:

> Assets/MyNameSpace.cs(7,25): error CS0103: The name 'print' does not exist in the current context

Of course, this requires some external libraries to pull from, so we’ll need to add in a directive to System. Our finished example looks like the following:

```
using UnityEngine;
namespace MyNameSpace
{
    public class MyClass
    {
        public void MyFunction() {
            print("hello from MyNameSpace");
        }
    }
}
```

# 6.10.2 Directives in Namespaces

Now we need to test out our new namespace and its contained class and function. To do this, we’ll need to start a new Example.cs and assign it to the camera in a new Unity 3D Scene.

```
using UnityEngine;
using System.Collections;
using MyNameSpace;//adding in a directive to our namespace
public class Example : MonoBehaviour {
```