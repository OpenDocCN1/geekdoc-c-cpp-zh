```
private UnityEngine.Object Bomber;
void UseDestroyBomber()
{
    Bomber = new SelfDestructor("Bomber");
    do
    {
        Bomber = null;
        GC.Collect(GC.MaxGeneration, GCCollectionMode.Forced, true);
    } while (Bomber != null);
}
```

In this code function we assign and destroy the SelfDestructor Bomber. The log shows the hello and goodbye immediately.

![](bbox=[0.32, 0.34, 0.66, 0.41])

Bomber inherits from Object, so we can store a variable as Bomber as UnityEngine.Object. A strange side effect of creating class wide variables is that they are sometimes created while the editor is running. This can be observed when the Bomber variable is changed to a SelfDestructor type.

![](bbox=[0.32, 0.51, 0.66, 0.66])

A mysterious “says goodbye.” appears in the first line and again after the “Bomber says hello.” lines. The general practice with Unity is to let Unity, or rather .NET, run its own garbage-collection (GC) cycles in the background untouched.

In general, GC in C# works automatically. For objects such as a struct, GC should be done very quickly. Only when you need to work with many class objects do you need to pay close attention to the number of objects that are being created.

The automatic GC is done in random intervals. Usually there is little consequence of the GC on a PC. The memory and CPU are running so fast that it’s imperceptible when the GC takes place.

On a mobile device, the GC can lead to a sudden loss in frame rate once every few seconds. The interval between GC cycles can be longer or shorter depending on how often objects are created. Because of this, it’s important to build some sort of scheme to track and destroy objects on your own. Forcing garbage collection is generally shunned upon. In the above log, does that mean we had three SelfDestructor objects in memory? It’s hard to say for sure, but it certainly seems that way. Because of these weird behaviors in the editor, it’s difficult to say exactly how things will react when garbage collection is forced.

For reasons of unpredictability, it’s better to create an object pool, this avoids the issue with creating and destroying many dozens or even hundreds of objects in the scene.