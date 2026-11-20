![](bbox=[0.112, 0.102, 0.885, 0.386])

As update events are sent to the Mirror object through the UpdateReflection class, we get an object that mirrors the originals position and rotation.

A simplified gameObject.Mirror() function call performs quite a lot of steps behind the scene to create what seems like a simple task. The reality of this means that what might seem like a simple task hides a large scope of complexity.

# ## 7.16.5 What We've Learned

Other interesting tricks that often come up in a small C# class in Unity 3D is limiting how much of a library is used. When you add directives such as using System;, you're including a heavy amount of memory that needs to be accessed. This memory isn't necessarily used when you're running the game; however, this is used when your code is compiled.

For ease of use, it's a simple matter to have a simple case like the following:

```
using Vec3 = UnityEngine.Vector3;
```

This shortens Vector3 into Vec3. Doing so helps to reduce namespace conflicts as well speeds up picking names in the Autocomplete feature in MonoDevelop. The normal behavior always has Vector3 above Vector3 in the pop-up list. After a while, this behavior can easily be replaced if you get used to using Vec3 instead.

The usual practice is to use the regular name, in case the rest of the library is needed. However, it's good to know that tricks like this are possible, in case you come across something strange. Working in Unity 3D places specific constraints around what code will and will not work when it comes to the full feature set that the .NET Framework has to offer.

The developers at Unity 3D are hard set on supporting many different platforms, and the lowest common denominator sets the height of the bar. Getting to know a language with a focus is great; this is why Unity 3D is a great stage for learning C#. Once you've gotten into how the language works, it's a good idea to explore other development environments where you can make games with the full .NET Framework. Never limit yourself.

# ## 7.17 Destructors

While you're busy creating objects, Unity 3D is busy cleaning them up. If you clean them up quickly, you limit how often and how long it takes Unity 3D to do this for you.