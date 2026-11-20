```
using UnityEngine;
using System.Collections;
using System.IO;
using System.Net.Sockets;
public class SomeNewClass
{
}
```

We're almost there, and now we get to a part that might be confusing.

```
using UnityEngine;
using System.Collections;
using System.IO;
using System.Net.Sockets;
public class SomeNewClass : MonoBehaviour
{
}
```

What is this: MonoBehaviour stuff that's coming in after our class identifier? You should be asking questions like this. We'll get around to answering this in mode depth in Chapter 6. MonoBehaviour is another class that the programmers at Unity 3D have written. SomeNewClass is now inheriting from the class MonoBehaviour; we'll dive into what this all means in Chapter 6.
A class is the fundamental system for C#. You're allowed to write classes with nothing in them; for instance, class NothingClass{} is a complete class structure. You can add a single type of data in a class and give it an identifier. In this case, class MyData{int SomeNumber;} is an entire object with one integer value called SomeNumber in it. On the other hand, a file without anything other than int NothingInParticular; is meaningless.
A class can also be a complex monster, with many different behaviors. It's not uncommon for a class to contain several hundred or even a few thousand lines of code. The general practice is for a class to be as small as possible. Once a class grows past a few hundred lines, it's often time to consider breaking the class into several smaller classes of reusable code.
The intent is to reduce the amount of code that could cause an error. Complex code means difficult code to debug.
What all of this means in relation to Unity 3D is that we need to write several short classes and add them to the same GameObject. The same goes for any other programming project. The more modular your code is, the easier it is to create complex behavior by creating different combinations of code.
A search on Microsoft's .NET Framework API Reference will help you look for functionality you would like to add to a class. The using UnityEngine; directive gives you access to Unity specific functions. The using System.IO; gives you access to reading and writing data to local storage. The online reference will show you many hundreds of namespaces you can include in your Unity project.
The API Browser is located at:
https://docs.microsoft.com/en-us/dotnet/api/
You'll want to navigate to the latest .NET Framework to see what tools are available, it's a long list!