
public class TwoThings<T, U> {
    T firstThing;
    U secondThing;
    public void AssignThings(T first, U second) {
        firstThing = first;
        secondThing = second;
    }
    public T GetFirstThing() {
        return firstThing;
    }
    public U GetSecondThing() {
        return secondThing;
    }
}

Here we use T and U as return values for the TwoThings<T, U> class. The public T GetFirstThing() returns T firstThing; and public U GetSecondThing() returns the value stored in secondThing. We can use LogTwoThings<T, U> to log the types of the objects that were used in the TwoThings class.

```
var mixedThings = new TwoThings<zombie, float>();
mixedThings.AssignThings(firstZombie, 1.0f);
LogTwoThings(mixedThings.GetFirstThing(), mixedThings.GetSecondThing());
```

This code snippet produces the following log output in the Console:

```
Generics+zombie
UnityEngine.Debug:Log(Object)
Generics:LogTwoThings(zombie, Single) (at Assets/Generics.cs:78)
Generics:Start () (at Assets/Generics.cs:103)
System.Single
UnityEngine.Debug:Log(Object)
Generics:LogTwoThings(zombie, Single) (at Assets/Generics.cs:79)
Generics:Start () (at Assets/Generics.cs:103)
```

We have to get used to where the T appears throughout the function or class in which it makes its appearance. Once the type for T is assigned in the declaration of the class or function, T becomes whatever type it was assigned.

## 7.14.6 What We've Learned

This chapter has covered a great deal about generics. In short, “Generic” is the term given to a type that can be assigned once the function or the class it appears in is used.

```
public void LogTwoThings<T, U, (U firstThing, T secondThing) {
```

We can change the order in the signature from the declaration of the generic identifiers. Of course, this leads to confusion, so it’s best to use them in order, although technically there are no adverse behaviors. The var keyword is handy, but mainly when dealing with generic types. It’s important to try to use explicitly typed variables where possible. Generics should only be used when there are no other alternatives. With this in mind, it’s good to know that you have options available to you when you find yourself cornered by your own data types.

Making collections of data by writing classes for each type is inefficient and excludes the ability to reuse code. When you need to make different functions for different situations that seem to behave in practically the same way, it’s a good opportunity to look at a generic method to take care of the task at hand.

The main drawback of the generic methods is that once you start using them, it's difficult to break the habit. If your code begins with too many generic types, you'll end up writing code that depends on var and <> in a myriad of different places.

This leads to type conflicts that are hard to track down. Debugging code with many generic classes and methods is difficult and can lead to a great deal of wasted time. In short, use them only when you have to.

In relation to Unity 3D there's a very useful function called GetComponent<T>(), which is used quite often.

```
var t = GetComponent<Transform>();
if (t is Transform)
{
    t.localPosition = new Vector3(1, 0, 0);
}
```

We might use the GetComponent function in a script to get a component in the game object our script is attached to. After we get the Transform component, it can be set. The alternative use is GetComponent(typeof(Transform)), which is a bit more verbose, but does the same thing.

## 7.15 Events

For many simple tasks, Unity 3D has provided some useful functions that update objects and execute when the object is first created in a world. There are event handlers in place ready for any mouse clicks which take place in the UI.

When an object receives a condition to act upon, any actions are usually limited to that object. With the tools we already know, we can probably find some way to spread out a message pretty easily, but they'd be awkward and use various static functions. This leads to spaghetti code: interdependent function calls leading to difficult debugging and long nights wondering why everything is broken.

Having a single large set of code that acts as the central switching board for the entire game becomes very cumbersome very quickly.

Delegates allow for many different cool tricks. Delegates with generic types allow for even more cool things, mostly notably, the event. An event acts as a container or a handy place to put any number of functions. When the event is called, all of the functions assigned to it are then called. It's a great system to notify another function that something has occurred that we were waiting for.

We identify a function with a declaration such as public void functionName(){//code statements}, something we've been doing already. Delegates are declared using delegate void delegateName(); depending on what you're trying to accomplish. First we'll start with the minimal parts to explain what's required, and then we'll go into an example of why it's useful.

### 7.15.1 A Basic Example

Starting the Events Unity 3D project, we'll attach a new C# class to the Main Camera and name it EventDispatcher. We'll want to see the whole code sample to observe where a delegate like this needs to be declared.

First you need a delegate to assign any functions to. This can happen anywhere outside of the class declaration. Normally, we put them after the directives. The EventHandler should be named based on what sort of event it will be handling. We'll decide on better names after we know how they're used.

```
using UnityEngine;
using System.Collections;
public delegate void EventHandler();
public class EventDispatcher : MonoBehaviour
{
    public event EventHandler OnEvent;
    //Use this for initialization
    void Start ()
    {
    }
//Update is called once per frame
void Update ()
{
{
}
}
}
```

After declaring public delegate void EventHandler();, we'll want to make a variable to use the handler inside of the class. With the new keyword event, we declare a new event with the public event EventHandler MyEvent; statement, and now we have an event to assign functions to.

So far we've assumed that we can only assign data to a variable. An event means that we can assign a function to a variable. When an event is used, all of the functions assigned to it will be called. This comes with a few conditions, which we'll see in action after a bit more setup. Let's create another new class called EventListener, which should look like the following:

```
using UnityEngine;
using System.Collections;
public class EventListener : MonoBehaviour
{
	// Use this for initialization
	void Start ()
	{
		EventDispatcher dispatcher = GameObject.Find
			("Main Camera").GetComponent<EventDispatcher>();
	}
	void CallMeMaybe()
	{
		Debug.Log("here's my number");
	}
	//Update is called once per frame
	void Update ()
	{
	{
	}
}
```

In the Start () function of the EventListener, we'll want to find the EventDispatcher component of the Main Camera where we have assigned the EventDispatcher. We can do this a number of ways which Unity 3D affords us, but using the GameObject.Find() function is the most simple for this example.

Once we've found dispatcher in the Main Camera by using GetComponent<EventDispatcher>(), we can then assign the event a new function. In this case, we have a short function called void CallMeMaybe(); which prints "here's my number" to the Console in Unity 3D.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_554_0.png)

The MyEvent from EventDispatcher should show up in the Autocomplete pop-up.

```
csharp
//Use this for initialization
void Start ()
{
    EventDispatcher dispatcher = GameObject.Find ("Main Camera").GetComponent<EventDispatcher> ();
    dispatcher.MyEvent += CallMeMaybe;
}
```

Here's where things get interesting. To add a function to Class.Event, you use += and the function name, in this case, dispatcher.MyEvent += CallMeMaybe; Also notice that there's no () after the function name is assigned.

I've added a Point light to the scene and assigned the EventListener class to it.

Now back in the EventDispatcher class, we will want some way to activate the event.

```
csharp
using UnityEngine;
using System.Collections;
public delegate void EventHandler();
public class EventDispatcher : MonoBehaviour
{
    public event EventHandler MyEvent;
    public bool SendEvent;
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        if (SendEvent)
        {
            MyEvent();
            SendEvent = false;
        }
    }
}
```

Here we've added a public bool called SendEvent. In the Update (), add in a simple if statement to call the event and turn SendEvent back to false. This way we can have a sort of button that executes the event when we turn the bool to true.
