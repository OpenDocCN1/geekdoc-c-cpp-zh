
{
    Debug.Log(name + " is updating.");
}
~DestroyMe()
{
    Debug.Log(name + " says goodbye.");
}
}

Then to make use of the function, we'll create a delegate and an event to update in the Example's Update () function.

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    DestroyMe dm;
    int counter = 10;
    delegate void updateHandler();
    event updateHandler updateEvent;
    //Use this for initialization
    void Start ()
    {
        dm = new DestroyMe("rob");
        updateEvent += dm.OnUpdate;
    }
    //Update is called once per frame
    void Update ()
    {
        if (updateEvent != null)
        {
            updateEvent();
            counter--;
            if (counter < 0)
            dm = null;
        }
    }
}
```

In this version of the class, we want to update the DestroyMe object 10 times with an event and then get rid of it. If we look at what happens when our counter runs down to 0, we set dm to null like before. However, we don't get a message that the destructor has been called, and the OnUpdate () function gets called every frame even after dm has been set to null.

```
void Update ()
{
    if (updateEvent != null)
    {
        updateEvent();
        counter--;
        if (counter < 0)
        {
            dm = null;
            updateEvent = null;
        }
    }
}
```

If we set the updateEvent to null, the OnUpdate () function stops getting called after 10 counts. However, we still don't see the DestroyMe's destructor being called. To force the GC we need to add in the using System; directive. This will give us access to the GC functions.

```
```csharp
void Update ()
{
    if (updateEvent != null)
    {
        updateEvent ();
        counter--;
        if (counter < 0)
        {
            dm = null;
            updateEvent = null;
            GC.Collect ();
        }
    }
}
```
```

By forcing GC to collect unreferenced classes, we can finally make sure that the object dm is cleaned out. Now after setting dm to null and updateEvent to null, and forcing GC, we get the expected hello, update, and goodbye from DestroyMe.

Therefore, if an updateEvent needs to get set to null, every other delegate that might be assigned to that event is also cleared out. If there were several objects relying on this event, we lose some of the ability to pick and choose which objects are added and removed from the event.

```
```csharp
using UnityEngine;
using System.Collections;
using System;
public class Example : MonoBehaviour
{
    DestroyMe dm;
    private int counter = 10;
    delegate void updateHandler();
    event updateHandler updateEvent;
    ArrayList DestroyerList = new ArrayList();
    //Use this for initialization
    void Start ()
    {
        dm = new DestroyMe("rob");
        updateEvent += dm.OnUpdate;
        //dm = null;
        DestroyerList.Add(new DestroyMe("white"));
        DestroyerList.Add(new DestroyMe("stubbs"));
        DestroyerList.Add(new DestroyMe("barney"));
    }
    //Update is called once per frame
    void Update ()
    {
        if (updateEvent != null)
        {
            updateEvent ();
            counter--;
            if (counter < 0)
            {
                //updateEvent = dm.OnUpdate;
                dm = null;
                updateEvent = null;
                GC.Collect();
            }
        }
    }
}
for (int i = 0; i < DestroyerList.Count; i++)
{
    DestroyMe d = DestroyerList [i] as DestroyMe;
    if (counter < 0)
    {
        if (d.name == "barney")
        {
            DestroyerList.Remove(DestroyerList [i]);
        }
    }
    d.OnUpdate ();
}
}
}
```
```

To be picky about which object is removed and updated, we can use an ArrayList. If we add three objects to the list, we can use their names to remove them from the list using a for loop. In the for loop, we can also call the object's OnUpdate () function.

Once the counter drops to 0 or less, we check if one of the object names is barney and remove him from the list. By running the code, we'll notice that barney updates 10 times, but his destructor isn't immediately called. We have to wait a few seconds to see his goodbye message.

```
for (int i = 0; i < DestroyerList.Count; i++)
{
    DestroyMe d = DestroyerList [i] as DestroyMe;
    if (counter < 0)
    {
        if (d.name == "barney")
        {
            DestroyerList.Remove(DestroyerList [i]);
            GC.Collect();
        }
    }
    d.OnUpdate ();
}
}
```

Even if we modify the if statement and add in a GC.Collect(), barney sits around for a few seconds before getting cleaned up. This becomes a problem if there are many different objects waiting to be cleaned up.

Here lies the problem with managed memory. When it comes to setting up and clearing out memory, C# has the bulk of the duties taken out of the programmer's hands. To have this sort of memory control, you'll need to use a programming language that allows for it. C# was engineered in such a way that prevents the software programmer from touching memory on this level.

This was done for a multitude of reasons. Prevention of access to objects that no longer exist or deletion of objects that are still in use are common problems in non-garbage-collected programming languages such as C or C++. C# was created to alleviate the work involved with allocation and deallocation of memory for every object.

The idea was that memory management was such a common problem that it would be better to have a more automatic system to take care of handling this job for you. The GC in C# is easy to work with, but it also prevents you from managing the memory more directly.

In most cases, this shouldn't ever be a major problem. GC is reliable; perhaps it just takes some time to believe that it's doing as much as it can as quickly as it can. There are systems in place which allow for more direct control over the memory. Unfortunately, Unity 3D cannot make use of them without a Pro license. This limitation takes the lessons involved with that out of the scope of this book.

## 7.17.3 What We've Learned

Destructors are used when manual clean up of a class is needed. When using classes based on any of the Unity 3D class objects, it's recommended you use the OnDestroy() function to clear any extra data created by the class. It's recommended that any class not based on a Unity 3D class use a destructor, though it's not a common practice to create classes not based on Unity 3D.

When classes add a delegate to an event, the destructor can be used to remove the delegate. Unfortunately, we can't use += removeEvent = -dm.OnUpdate(); to remove the reference to object dm. This still leaves behind some traces to dm in the memory and prevents GC from cleaning out the object.

Garbage collection happens in regular intervals, usually about a second between each pass through the heap. The heap is a pile of memory that can become disorganized. When an object is removed, it leaves behind a gap. After many hundreds of objects are created and destroyed, the heap can become a cube of Swiss cheese of usable and unusable spaces. Garbage collection tries to mitigate and clean the heap as often as it can. If the heap were processed any more, then performance in maintaining clean memory would take over your CPU cycles.

The balance between performance and memory management isn't always to your benefit. As improvements are made, there may be speed gains, but it's up to you to keep your use of memory as slim as possible to allow for quick GC passes.

This is one of the reasons why a struct is preferable over a class. Structs are allocated to a different section of memory for your game and thus doesn't need to be garbage collected at all. This isn't true if a struct is stored as a part of a class.

In the end, C# allows for so many different ways to use the language; the benefit far outreaches the limitation of memory management. Your task of creating a game shouldn't be hindered by the nit-gritty of poking holes in memory and trying to fill them in manually. This sort of stuff isn't fun and should be left to the folks writing C# to figure out later on.

## 7.18 Concurrency or Coroutines

So far, everything that has been talked about has been for writing code that is executed in order. As the code is executed, each statement must wait until the preceding statement has completed its task. For the most part, this is done exceedingly fast.

### 7.18.1 Yield

We've gone over the use of IEnumerator earlier; it's a handy interface for more than one reason. The IEnumerator is notable for iterating over an array; in addition, it also allows the use of yield. The primary reason for the yield keyword was to allow a computer to continue with a function and allow something like our Update () loop to come back to the function using the yield statement.

For instance, if we had a task that might take more than a single update frame to complete, we could use a function with a yield; this works only with a function that is an IEnumerator. This means that the function starts when it's called, but then allows us to come back to it again and check on how it's doing.

For instance, a really slow function, which fills the scene with 40,000 randomly placed cubes, might take a while to complete.

```
void Start ()
{
    FillUpObjects();
}

void FillUpObjects() {
    LotsOfObjects = new GameObject[40000];
    for(int i = 0; i < 40000; i++) {
        GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
        g.name = i.ToString() + " _cube";
```
