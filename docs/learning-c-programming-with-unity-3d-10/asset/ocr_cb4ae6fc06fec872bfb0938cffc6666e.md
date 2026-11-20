```
this.me = GameObject.CreatePrimitive(PrimitiveType.Cube);
break;
case Shapes.Sphere:
    this.me = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    break;
}
}
```

Setting up both the base class and the immediate child at the same time reduces the number of places you might have to go in order to find any problem in the code. This still isn't the best use case; however, when implementing various interfaces, you can have a different class as a helper for each interface being implemented. This certainly helps separate the different tasks. Suppose, for instance, that the BaseClass looked something like the following:

```
using UnityEngine;
using System.Collections;
public abstract partial class BaseClass : IEnumerator, ICollection {
    #region BaseProperties
    #endregion BaseMethods
}
```

Both the IEnumerator and the ICollection interfaces are rather complicated. Having BaseClassIEnumerator.cs and BaseClassICollection.cs would help. Each one would start the same as BaseClass, but the contents of each would be related to the interface they are implementing. Thanks to MonoDevelop, we have a quick way to generate the code we need.

```
public abstract partial class BaseClass : IEnumerator, ICollection
{
}
```

![](bbox=[0.256, 0.543, 0.583, 0.733])