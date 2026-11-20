
accessor to follow the IThing interface. Without public string ThingName{get;set;} defined, we get the following error:

```
Assets/Zombie.cs(4,14): error CS0535: 'Zombie' does not implement interface member 'IThing.ThingName.get'
Assets/Zombie.cs(4,14): error CS0535: 'Zombie' does not implement interface member 'IThing.ThingName.set'
```

A programmer needs to know quickly when an error has occurred. I’ve heard people say “fail fast and fail often” to describe rapid development in small game studios. There are many reasons for this, and finding bugs in your code is one of them. Interfaces ensure that when game objects follow the proper setup you might want to use in your game. We should be careful when instantiating a class that is based on MonoBehaviour. Using the following code fragment will give us an error:

```
void Start ()
{
    Toaster T = new Toaster();
    T.ThingName = "Talkie";
    print(T.ThingName);
    //Zombie Z = new Zombie();
    //Zombie Z = new Zombie Object, new won't work
}
```

The error looks like the following:

```
You are trying to create a MonoBehaviour using the 'new' keyword. This is not allowed. MonoBehaviours can only be added using AddComponent(). Alternatively, your script can inherit from ScriptableObject or no base class at all
UnityEngine.MonoBehaviour:.ctor()
Zombie:.ctor()
Example:Start () (at Assets/Example.cs:11)
```

To remedy the error that this produces, we'll have to use gameObject.AddComponent(). Therefore, the code should look a bit more like the following:

```
void Start ()
{
    Toaster T = new Toaster();
    T.ThingName = "Talkie";
    Zombie Z = gameObject.AddComponent("Zombie");
}
```

However, we still get an error.

```
Assets/Example.cs(11,24): error CS0266: Cannot implicitly convert type 'UnityEngine.Component' to 'Zombie'. An explicit conversion exists (are you missing a cast?)
```

Ah, yes, of course! We're adding a gameObject component, so right now we're saying that we'd like a Zombie Z, but we're creating by instantiating a gameObject component. Therefore, we need to convert the gameObject component into a Zombie before it's assigned to Zombie Z. This means that our final code fragment in the Example.cs file should look like the following:

```
void Start ()
{
    Toaster T = new Toaster();
    T.ThingName = "Talkie";
    print(T.ThingName);
    Zombie Z = (Zombie)gameObject.AddComponent("Zombie");
    Z.ThingName = "Stubbs";
    print(Z.ThingName);
}
```

Now we've created a gameObject that uses the IThing interface. Both Toaster and Zombie implement the same interface. Therefore, we can assign both a name and get that name to print. We can ensure that everything using interface IThing has a ThingName we can get and set.

If you check-in Unity's attribute editor after running the code, you'll notice that a new component has indeed been added to the camera. Because we based Zombie on MonoBehaviour and implemented the IThing interface, we also get the benefit of Start() and Update() along with compatibility with all IThing functionality.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_510_0.png)

### 7.9.2 Interface Methods

We looked at a basic field property access to interfaces with ThingName{get; set;}, but what about functions? To get to that, we're going to add a basic function to the IThing interface. Our thing should be able to say hello, or at least print something to the Console.

```
public interface IThing
{
    string ThingName
    {
        get;
        set;
    }
    void SayHello();
}
```

As soon as we add the void SayHello(); function to the interface, we get a warning in Unity 3D, reminding us that some classes don't implement the SayHello(); interface member.

> Assets/Toaster.cs(4,14): error CS0535: 'Toaster' does not implement interface member 'IThing.SayHello()'

To remedy this, we should add the function to the Toaster.

```
using UnityEngine;
using System.Collections;
public class Toaster : IThing
{
    private string ToasterName;
    public string ThingName
    {
        get
        {
            return ToasterName;
        }
        set
        {
            ToasterName = value;
        }
    }
    public void SayHello()
    {
        Debug.Log("howdy doody do.");
    }
}
```

Because Toaster doesn't have MonoBehaviour to inherit from, you lose print(). Thankfully, Debug.Log() is found in the UnityEngine directives that are handy when it comes to finding useful functions. In your game, you might want the sayHello() function play a sound and play some animation to make this function more meaningful. The interesting thing here is that we do need to make any interface members public.

The accessor for ThingName is a public string. The SayHello() function is also public.

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour, IThing
{
    private string ZombieName;
    public string ThingName
    {
        get
        {
            return ZombieName;
        }
        set
        {
            ZombieName = value;
        }
    }
    public void SayHello()
    {
        print("brains");
    }
    void Start ()
    {
    }
    void Update ()
    {
    }
}
```

In our Zombie, which also implements the IThing interface, add the public SayHello() function as well. Of course, the Zombie doesn't share the same ideas as the Toaster, so his greeting should be different. Having different classes have the same function identifiers but with differing operations within the function is what allows us to maintain consistency.

### 7.9.2.1 Breaking a Fixing

While you’re coding up a storm, you’ll be writing a great deal of code that need to be constantly updated. It’s very common to add a feature to an interface or a base class, and then need to do many code updates. In some cases, your errors may span across multiple files.

Fear not; this is just a part of programming. For instance, when you add a small bit of code to an interface, you’ll need to find everything that uses the interface and add the new changes to them. This can be time consuming, but if the feature is important, it’s worth the effort.

When you start making changes, it’s sometimes easier to let the compiler find the locations where changes need to be made. For instance, when we added the SayHello() method to IThing, we got some errors telling us what line the error occurred on. If we implemented several classes that used IThing as an interface, we’d get multiple errors. Each error informs us where we need to go to add in our changes.

Thankfully, you can double click on the error information in Unity 3D and MonoDevelop will open the file and jump the cursor to the error’s location. The errors and warnings are there to help you, not to remind you that you’re doing things wrong.

### 7.9.3 Multiple Interfaces

In C# we do not have the ability to inherit from multiple classes. This means to create a zombie bear we can’t inherit the members of both a zombie and a bear. However, we can implement both interfaces. For this we need to add in a new interface called IDamage.

```
using UnityEngine;
using System.Collections;
interface IDamage
{
    int HitPoints {get; set;}
    void TakeDamage(int damage);
    void HealDamage(int damage);
}
```

We’ve added three members to the interface IDamage. We need to be pretty clear in our coding as to what we’re going to use the interface members for.

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour, IThing, IDamage
{
    private string ZombieName;
    private int ZombieHitPoints;
    public int HitPoints
    {
        get
        {
            return ZombieHitPoints;
        }
        set
        {
            ZombieHitPoints = value;
        }
    }
    public void TakeDamage(int damage)
    {
        ZombieHitPoints -= damage;
        //zombies take damage from baseball bats
    }
    public void HealDamage(int damage)
    {
        return;
        //zombies can't be healed
    }
    public string ThingName
    {
        get
        {
            return ZombieName;
        }
        set
        {
            ZombieName = value;
        }
    }
    public void SayHello()
    {
        print("brains");
    }
    void Start ()
    {
    }
    void Update ()
    {
    }
}
```

When we add IDamage after IThing, we're reminded by warnings popping up in the Unity 3D Console to implement the interface. Therefore, we add in the accessor for the HitPoints, and then implement the zombie's version of TakeDamage() and HealDamage(). It's up to you to decide what happens when you try to heal a zombie.

### 7.9.4 IComparer

Building a collection of interfaces makes sense so long as the interfaces provide necessary functionality. The interfaces provided by C# offer more interesting possibilities in that they can be customized for any suited purpose.

The ArrayList isn't complete without having our own method to sort. The sorts require a customized version of the IComparer interface. In this interface, we have the public int Compare() function that takes two objects. We've added a third term called Target. This can be assigned after the DistanceComparer has been instanced. Therefore, after DistanceComparer dc; has been created with the new keyword, we assign the Target to another GameObject in the scene.

```
using UnityEngine;
using System.Collections;
using System.Collections.Generic;
public class DistanceComparer : IComparer
{
    public GameObject Target;
    public int Compare(object x, object y)
    {
        GameObject xObj = (GameObject)x;
```
