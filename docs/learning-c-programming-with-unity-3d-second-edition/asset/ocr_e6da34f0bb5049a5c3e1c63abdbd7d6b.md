A new struct called PublicBoxParams lives outside of the Structs class scope. This changes the PublicBoxParams into a globally accessible struct.
When a class is made, its contents are encapsulated within curly braces. The variables or functions
created inside of the class contents are members of that class. Should any new enum or struct be moved
outside of that class, it becomes a globally declared object.

# ## 6.8.6 Global Access

In practice, it's a good idea to have a more central location for your globally accessible structs and enums.
The term global just means to be accessible to the entire project. An additional class in the project called
Globals.cs can contain the following code:

```
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
/* ... */
public struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```
```

With something as simple as this, we're able to create a central location for all globally accessible
information. Starting with simple things such as public struct BoxParameters, we can then continually add
more and more useful information to our globally accessible data. Each C# script file need not declare
a class. Although it's common, it's not restrictively enforced that a C# script file contains a class. Utility
files like Globals.cs are handy and can provide a clean system in which each programmer on a team can
find handy structures that can be shared between different objects in the scene.

# ## 6.8.7 What We've Learned

In Section 6.8.6, we talked about global access. This concept is not that new. When you write a class,
in this case Structs, it's accessible by any other class. Therefore, when we assigned Structs to the Struct
game object in the scene, it's able to use the global version of BoxParameters.

```
```csharp
public class OtherClass
{
    //BoxParams Not accesible
    BoxParameters box;
    ////Public Box Params is visible!

    BoxParameters globalBox;
    // Found in Global.cs
}
```
```