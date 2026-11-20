```
{
    Debug.Log("second delegate: " + a);
}
void Start ()
{
    if (del == null)
    {
        del += FirstDelegate;
        del = SecondDelegate;
        del(3); //prints "first delegate: 3"
        //and "second delegate: 3"
    }
}
```

This code stacks more functions onto our delegate. When this code is run, we get both first delegate: 3 and second delegate: 3 printed to the Console panel in Unity 3D. The feature sounds cool, but when is it used? More importantly, how does this feature make C# more useful?
Once we get into events and event management, we’ll get a clearer picture of what delegate functions are really used for, but it’s important to understand how to create and assign delegates before we get to events. Events are basically functions that call other functions when something specific is triggered. Usually collision events and input events need to trigger user-defined events.

This is where delegates become important. The event that was initially written by the Unity 3D programmers doesn’t have a specific task because they don’t know what you have in mind when a key is pressed or a collision occurs on a game object. They leave the definition of what to do on the event up to you to define in your own function. To use the event, we need to match the signature of the event with our own function. Then we assign the function we wrote to the event written by the Unity 3D programmers.

# 7.8.4 Using Delegates

A delegate is basically a type, like any other int or float. This also means we’re allowed to pass them to functions as though they were variables as well. This might be somewhat of a surprise; C# allows for many very surprising behaviors. In a function, you’re allowed something as simple as int AddNumbers(int a, int b), but we’re also allowed to do something more complex, like the following:

```
using UnityEngine;
using System.Collections;

public class Delegates : MonoBehaviour
{
    delegate int MyDelegate();
    //Use this for initialization
    void Start ()
    {
        UseDelegate(GetThree);
    }

    int GetThree()
    {
        return 3;
    }

    void UseDelegate(MyDelegate mDelegate)
    {
        int gotNumber = mDelegate();
        Debug.Log(gotNumber);
    }
}
```

The above code declares a delegate called MyDelegate() that then becomes a type. The type it has turned into is indicated when it’s declared; it’s signature determines how it’s used. MyDelegate() must