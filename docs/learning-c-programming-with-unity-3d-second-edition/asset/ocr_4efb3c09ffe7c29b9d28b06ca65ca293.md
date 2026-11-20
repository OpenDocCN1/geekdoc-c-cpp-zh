To biologists the species Agaricus bisporus, the average button mushroom, belongs to the genus Agaricus of the family Agaricaceae of the order Agaricales in the phylum Basidiomycota in the kingdom Fungi. That’s quite a mouthful, even if you don’t like them on pizza.

In a very similar way, when you create a Zombie: MonoBehaviour, you are creating a class Zombie based on MonoBehaviour, Behaviour, Component, Object, and object. Notice that Object with an uppercase O is based on object with a lowercase o.

In this ranking and categorizing of mushrooms and zombies, the hierarchy that is formed means there are common traits shared among objects. A death cap mushroom is a fungus like a button mushroom. Both share common traits, reproduce by spreading spores, and have similar structures made of chitin. One of these makes pizza deadly, and the other just makes pizza yummy.

In a similar way, all of the classes we’ve written based on MonoBehaviour share common features, for example, Start() and Update(). From Behavior, they are inherit enabled. From Component, they inherit various messaging and component properties. UnityEngine.Object gives them the ability to instantiate or destroy themselves and find one another. Finally, System.Object gives them all ToString().

Nature might take eons to create a new class of life. For a programmer, a new class in Unity 3D just takes a few mouse clicks. Programmers also have the ability to override how inherited functions behave. However, unexpected behaviors usually result in bugs. To control this, it’s best to put preventative measures around inherited functions through encapsulation and special controls.

# 6.23.1 Sealed

The sealed prefix to a function is one of the systems that allows you to control how a function is inherited. Once you’ve written a well-constructed class, it’s a good idea to go back and prevent anyone from breaking it. The sealed keyword prevents a class member from being misused by a child inheriting the member.

One commonly sealed class is a timer. The timer should have some features such as setting the length of time for the timer, asking for how much time is left, pausing and restarting the timer, and events for when the timer ends and starts.

If you want all of the timers to behave exactly the same, then they’ll have to prevent anyone from making any unnecessary modifications to the timer class. This is why you need to be sealed. A sealed class is meant to prevent any further modifications from the point where it has been sealed.

# 6.23.1.1 A Basic Example

Adding in the sealed keyword before the class keyword does the trick. Once this is added, no class can inherit from the class. In the ControllingInheritance_Scene open the ControllingInheritance script on the appropriately named game object.

```
sealed class FinalizedObject
{
}

class InheritFromSealed : FinalizedObject
{
}
/* cannot derive from sealed type 'ControllingInheritance.FinalizedObject' */
```

Once in place, you can create another class in an attempt to inherit from it. The following class tries to inherit from the sealed class. It would be easy to remove the sealed keyword from the class and open it up for basing more classes on it. However, this does inform you that you are indeed making a change that isn’t intended. This behavior is meant to limit the amount of tampering of a class written to do something specific. Usually, classes written with sealed are for very basic and very widely available functions that shouldn’t require any other class to inherit from it.

We do have one option open to us in order to add additional functionality to a sealed class.