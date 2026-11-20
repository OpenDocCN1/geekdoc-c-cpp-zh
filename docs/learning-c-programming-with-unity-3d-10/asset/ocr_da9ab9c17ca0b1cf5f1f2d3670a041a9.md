finished populating a level. Likewise, in a complex game, we might spend some time opening several scenes and want to know when it's safe to allow the player to jump into the level and begin a game.

When one task begins, it's sometimes difficult to know when the task has finished. In a single function, it's easy to assume that you know a statement has completed when the following statement begins. When a statement triggers, an entire separate series of independent functions is executed; the following statement can execute before the independent functions finish. This happens most often with concurrent tasks.

A reference between objects can't be made unless both are present in a scene at the same time. This becomes a problem when we have objects in one scene that rely on objects in another scene that is just to be loaded. To get around this order of loading, it would be useful to have an event, like events we just used, to fire off when a scene has finished loading.

Managing when and how a function is called is a simple matter of setting up a delegate to call when a task is done. Once the task is complete, the delegate is called and any assigned functions are then executed. The concept is to launch a task-specific function and make that function aware that there's some other function that has to be called when the task is done.

# 7.20.1 A Basic Example

In the Callbacks project, we have a SimpleCallback.cs attached to a Sphere. The following code has just a few functions to get us started with.

```
```csharp
using UnityEngine;
using System.Collections;

public class SimpleCallback : MonoBehaviour {
    delegate void delegateCaller();
    delegateCaller caller = FunctionToCall;

    static void FunctionToCall()
    {
        Debug.Log("You called?");
    }

    void Start ()
    {
        StartCoroutine(StartsATask());
    }

    IEnumerator StartsATask()
    {
        Debug.Log("starting");
        yield return new WaitForSeconds(1);
        Debug.Log("finishing");
        caller();
    }
}
```
```

This begins with a delegate void delegateCaller(); that allows us to create a place to assign functions. The assignment here happens on the following line where we use the identifier of the new delegate delegateCaller and create a variable caller. The caller variable is then assigned FunctionToCall(), which simply sends “You called?” to the Console panel.

To test this out, we use a function StartsATask() that begins with “starting.” The first Debug.Log() function is followed by a yield return new WaitForSeconds(1), which tells Unity to hold off on executing the next line for a second. This is followed by “finishing” and then calling the assigned delegateCaller caller().

The StartsATask() called FunctionToCall() when it was done. The callback in this case is FunctionToCall(), that waited a second for the yield to execute. As far as simple examples go, this is nicely self-contained. There are a couple of caveats here: FunctionToCall() is static. That is to say that the callback for this class is a static function and will be shared across all instances of the class.