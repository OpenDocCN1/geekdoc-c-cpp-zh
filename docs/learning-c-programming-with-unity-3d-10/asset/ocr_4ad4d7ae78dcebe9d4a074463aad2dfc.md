# 6.13.2 Class Inheritance

We've seen a bit about how a function can inherit some attributes from a previous version of a class. To see how this works, create a couple of nested classes in a new C# file named Monsters.

```
using UnityEngine;
using System.Collections;
public class Monsters : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
    }
    class Monster
    {
        public int HitPoints;
    }
    class Zombie : Monster
    {
        public int BrainsEaten = 0;
    }
    class Vampire : Monster
    {
        public int BloodSucked = 0;
    }
}
```

In the public class Monsters, we've added at the bottom a class Monster and a class Zombie as well as a class Vampire. Both Zombie and Vampire are followed with : Monster to indicate that they are both inheriting functions and fields from Monster. Note all this is happening within one C# file called Monsters (plural).

# 6.13.2.1 Sharing Common Attributes

The whole point of inheritance is the ability to create a general class of object from which child objects can inherit the same properties. If all of the characters in a game are going to share a system for taking damage, then they should all use the same system. Games use "mechanics" as a generalized term for game rules. Often used like "this game's mechanics are fun." Recovering health, taking damage, and interacting with objects should all be added to what is called a base class.

Consider building base classes for things such as destructible objects and monsters. Base classes allow for the multitude of objects in your game to have hitpoints and share the ability of the player to interact with them. Breaking down a door and basting away a zombie shouldn't require a different set of code to accomplish the same thing.

By adding public int HitPoints to Monster, we've given both Zombie and Vampire a HitPoints variable. This is a main strength of why we need to use inheritance. Objects that share common attributes should be able to share that data. We need to make this public so that when the class is used, you can access the HitPoints variable from outside of the class. To demonstrate, we'll need to make some instances of both the zombie and the vampire.