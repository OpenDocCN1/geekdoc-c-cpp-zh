Variables that are unique to each instance of a class are called instance variables. All instances of the class will share the static variable's value regardless of their instantiated values.

If we create a mob of zombies, we might find it important to maintain a certain number of zombies. Too many and the computer will have problems keeping up. Too few and the player will go around with nothing to shoot at. To give ourselves an easier time, we can give each zombie a telepathic connection with all other zombies. A programmer would call this a static variable or a static function.

As we've seen, variables usually live a short and isolated life. For instance, the variable used in the ever-powerful for loop exists only within the for loop's code block. Once the loop is done, the variable in the for loop is no longer used and can't be accessed outside of the loop.

```
for (int i = 0; i < 10; i++)
{
    print(i); //prints 1 to 10
}
//i no longer exists
print(i); //error, i is undefined
```

Now that we're creating objects based on classes, we need to make those classes interact with one another in a more convenient way. To keep track of the number of undead zombies in a scene, we could have the player keep track; as each zombie is created or destroyed, a message could be sent to the player.

The Player class keeping track of important zombie data is awkward. Zombie-related data should remain in the zombie class, unrelated classes should not depend on one another in this way. The more spread out your code gets, the more problems you'll have debugging the code. Creating self-contained classes is important, and prevents a web of interdependence, sometimes referred to as spaghetti code.

Remember that when an object is created it's instantiated from a single original blueprint, which can include some variables that are shared between each instance of the class. With static variables instantiated cases can talk to the blueprint for a common connection between any new instances made from it.

# 5.5.2.1 A Basic Example

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour
{
    static int numZombies;
    //Use this for initialization
    void Start ()
    {
        numZombies++;
    }
}
```

Here, in a pretty simple-looking zombie class, we've got a static keyword placed before an int identified as numZombies. This statement turns int numZombies, which would normally be confined to this class alone, to an int that's shared among all zombies. As Unity 3D creates more zombies, each zombie has its Start () function called once the class has been instantiated: numZombies increments by 1.