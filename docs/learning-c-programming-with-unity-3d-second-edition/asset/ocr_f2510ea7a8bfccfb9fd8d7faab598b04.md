The keyword using allows us access to the contents of the library where MonoDevelop is living inside of. To allow us to inherit from MonoBehaviour, we need to add in the UnityEngine library with the statement `using UnityEngine;`.

In Visual Studio open the Solution Explorer under View >> Solution Explorer.

![](bbox=[0.22, 0.17, 0.78, 0.32])

Then expand the References hierarchy, and select UnityEngine by double clicking it. An Object Viewer panel opens with a long list of objects living in the UnityEngine library. Change to the NameSpaces view of the object viewer by right clicking on the UnityEngine object and expand the UnityEngine object to reveal all of the different object types contained in UnityEngine.

![](bbox=[0.3, 0.42, 0.7, 0.55])

To summarize, UnityEngine is a library written by Unity's programmers. This library contains MonoBehaviour, a class that is required for our C# code to communicate with Unity's game object related functions. To use the MonoBehaviour functions, we tell our class to inherit from it. The gameObject with your behavior will then connect to the rest of Unity through the code in the MonoBehaviour class.

# ## 5.3.1 Class Members

To see how classes and inheritance works together to make something useful, we'll look at building a simple character class. One important reason to create a base class for a character is to reduce the necessity of writing redundant code. If all characters will have a name, then it's certainly useful for all characters to use the same string variable to store their names.

To use programmer nomenclature, start with a 'BaseCharacter.cs' to store attributes common among all the characters in the game. You'll find this in the Assets directory of the Chapter 5 Unity Project.

```
public class BaseCharacter : MonoBehaviour
{
}
```

This BaseCharacter.cs is now an object. When you declare a class, its identifier is an important name to identify the class by. The keyword class tells the computer to hold onto the following word as a new type of data. Each class's identifier basically becomes a new reserved word, much like a keyword, with special meaning.