
### 5.5.1 A Basic Example

Let's start with the Static project; begin by opening the scene in the Unity 3D Assets Directory. The Main Camera in the scene should have the Player component attached.

```
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
    }

    //Update is called once per frame
    void Update ()
    {
        //add in a check for the A key
        bool AKey = Input.GetKey(KeyCode.A);
        if (AKey)
        {
            Debug.Log("AKey");
        }
    }
}
```

The code here will send the following to the Console panel in Unity 3D.

```
AKey
UnityEngine.Debug:Log(Object)
Player:Update () (at Assets/Player.cs:15)
```

The KeyCode class has a public variable for each key on your computer's keyboard. Each variable returns true when the key on the keyboard is pressed. The Input.GetKey() function returns the bool value based on which the key is checked in the KeyCode class. We assign the bool AKey to the returned value from the Input.GetKey(KeyCode.A) function. The statement if (AKey) then executes the Debug.Log("AKey") which then prints out AKey on the Unity Console window. The GetKey() function is a member of the Input class and is accessed by using the . or dot operator. Now that we're reading libraries we need to know how to get to the members of the classes we're looking at.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_212_0.png)

Select the GetKey() and go to the definition of this function. You can do this by right clicking on the word and selecting Go To Definition in the pop-up. This will open the Assembly Browser, where we'll be shown the function's definition. We've shown public static bool GetKey(KeyCode code) as the function's definition.

This process provides us with the beginnings of a player controller script. Filling in the rest of the WASD keys on the keyboard will allow you to log the rest of the most common movement keys on your keyboard. The Input class is found in UnityEngine that was included in this class with the using UnityEngine directive at the top of the class.

From previous chapter lessons, you might imagine we'd need to create an instance of Input to make use of its member functions or fields. This might look like the following:

```
void Update ()
{
    Input MyInput = new Input();
    bool AKey = MyInput.GetKey(KeyCode.A);
    Debug.Log(AKey);
}
```

While this syntactically makes sense, you're better off not creating new instances of the Input class. The GetKey() function is static, so there's no need to create an instance of Input to use the function. This will make more sense once we write our own static function later in this chapter. However, should we actually try to use MyInput as an object, we'd have some problems.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_213_0.png)

When we check for any functions in the MyInput object after it's been instantiated, we won't find anything useful. The only things available are universal among all things inheriting from the object class. We'll get to what the object class is in Section 6.13.4, about inheritance, but for now, just assume that these functions will appear or act the same for pretty much anything you are allowed to make an instance of.

The lack of functions or variables is due to the fact that all of the functions and variables have been marked as `static`, so they're inaccessible through an `instance` of Input. Statically marked functions and variables become inaccessible through an instance. This inaccessibility is related to an object's interface and encapsulation. This doesn't mean that they are completely inaccessible, however, but to see them, we'll need to write our own class with our own functions and variables.

### 5.5.2 Static Variables

Let's start off with a simple concept: a static variable. Using our previous analogy of toasters, each new toaster built in a factory has a unique identity. Each unit built would have a different serial number. Once in someone's house, the number of times the toasters have been used, when they are turned on and begin to toast, and their location in the world are all unique to each toaster. What they all share is the total number of toasters that exist.

The static keyword means that the function or variable is global to the class it's declared in. Let's make this clear: by declaring a variable as `static`, as in `static int i;`, you're indicating that you want to use the `int i` without needing to make an instance of the class that the variable is found in.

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

### 5.5.2.1 A Basic Example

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

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_215_0.png)

With the above code attached to a collection of four different capsules, we'll better be able to see how many zombies are in the scene through code. Just be sure that each capsule has the zombie script attached.

```
void Start ()
{
    numZombies++;
    Debug.Log(numZombies);
}
```

The Debug.Log() function in each Zombie's Start () function prints out the numZombies int value. Each new instance of a Zombie increments the same numZombies variable.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_215_1.png)

Based on how many zombies are around, you can change a zombie's behavior, making them more aggressive, perhaps. Maybe only after five zombies have been spawned, they'll join one another and perform a dance routine. Having a shared property makes keeping track of a similar variable much easier.

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour {
    int numZombies; //no longer static
    // Use this for initialization
    void Start () {
        numZombies++;
        Debug.Log(numZombies);
    }
}
```

When the same code is run without static before the numZombies variable, the following output is the result:

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_216_0.png)

The numZombies value is independent to each instance of the zombie class. When each new Zombie instance is created it’s numZombies int is initialized independently to 0. When the Start() function is called in each zombie instance the numZombies value is incremented independently from 0 to 1. Therefore when white, rob and stubs call their own Start() function their own instance of the numZombies int is incremented, numZombies doesn’t get incremented for all zombies because it’s not static.

This is an interesting concept here. Up to this point, we’ve been thinking of classes as encapsulated independent entities. With the static keyword, there’s a way to keep the separated objects connected to one another through a variable. This raises the question: Can this be done with functions?

### 5.5.3 Static Functions

Static functions act on behalf of all instances of the class they are a member of. They work only with static variables of the class. If we extend our zombie class with a new static function, we can use the zombie
