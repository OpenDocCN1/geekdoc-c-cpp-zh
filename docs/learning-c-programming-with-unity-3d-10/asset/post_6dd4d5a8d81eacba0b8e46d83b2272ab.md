
If an event is called and there is nobody to receive the call, then we get a NullReferenceException. To fix this we simply put in a check to make sure that the event isn't null, which should always be done.

```csharp
if (ProperEvent != null)
{
    ProperEvent(this, new EventArgs<float>(3.14f));
}
```

Next we'll want to have the light prepare a function to receive the call. In the EventListener class, we'll add in the following function to take the event as it comes in.

```csharp
public void ProximityEvent(object sender, EventArgs e)
{
    EventArgs<float> eVal = (EventArgs<float>)e;
    Debug.Log(eVal.Value);
}
```

This will take the EventArg e and cast it to the proper generic version of the function we're looking for. EventArgs<float> eVal is the proper form for setting up a variable for a generic type. To cast it to EventArgs<float>, use (EventArgs<float>)e to do the cast to the expected type. It's important to note the use of casting in this situation. The type variable structure is an explicit cast. Don't let the EventArgs<T> confuse you with the extra <> in the parentheses. Once cast to EventArgs<float>, the public T Value inside of that class is now accessible.

EventListener should add itself to EventDispatcher's ProperEvent. When ProperEvent() in EventDispatcher is called, ProximityEvent() in EventListener is also called.

```csharp
void Start ()
{
    EventDispatcher dispatcher =
    GameObject.Find("Main Camera").GetComponent<EventDispatcher>();
    dispatcher.ProperEvent += ProximityEvent;
}
```

Therefore, we should be having 3.14 being sent out from EventListener. We can still use the same bool as we did earlier to check on the effectiveness of the event. Now it's a good idea to set up a real system to raise these events. The EventDispatcher should be the only one with any code in the Update() function.

```csharp
private bool isClose;
void Update ()
{
    GameObject target =
    GameObject.Find("Point light");
    Vector3 targetVector =
    target.transform.position - transform.position;
    float distanceToTarget = targetVector.magnitude;
    if (distanceToTarget < 10 && isClose)
    {
        ProperEvent(this, new EventArgs<float>(distanceToTarget));
        isClose = true;
    }
    if (distanceToTarget > 10 && isClose)
    {
        ProperEvent(this, new EventArgs<float>(distanceToTarget));
        isClose = false;
    }
}
```

Here we check to see if we're near the light target. We do the same sort of function to check for our distance away from the target. If we're close to the target, we change isClose to true, and if we're not, we turn isClose to false. This way we can keep the event from firing every time Update() is evaluated.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_561_0.png)

Now if we run the game and move the Main Camera around the light in the scene, we get some numbers popping up in the Console panel. Now all we need to do is make some decisions on what to do with the incoming EventArg within the ProximityEvent function. Back in the EventListener, we change the ProximityEvent function to the following:

```csharp
public void ProximityEvent(object sender, EventArgs e)
{
    EventArgs<float> eVal = (EventArgs<float>)e;
    if(eVal.Value > 10)
    {
        gameObject.GetComponent<Light>().intensity = 0.1f;
    }
    else
    {
        gameObject.GetComponent<Light>().intensity = 2.0f;
    }
    Debug.Log(eVal.Value);
}
```

With this we'll get the behavior we found in EventListener's Update() function earlier.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_562_0.png)

The key difference here is the fact that this evaluation is not happening in the Update() loop of the light. However, we have a dreadful problem. If we duplicate this light, the Main Camera's EventDispatcher will send the same EventArg to all of the EventListeners.

To solve this problem, we have to come up with a few different solutions. First is the fact that there will be multiple lights in the scene. This means that GameObject.Find will not be able to return everything in the scene. Next is our bool that prevents the event from firing multiple times.

The isClose is now a property relative to the light, not the Main Camera, so we'll move that to the EventListener class living on the light itself. Next we'll want to iterate through an array of lights, so that means a different system to finding each light in the scene.

FindByTag is a much better system, so we'll want to select all of the lights in the scene and assign them a new tag.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_0.png)

Select Point light on the Inspector panel, select the pop-up next to Tag, and pick Add Tag ... at the bottom of the list.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_1.png)

Enter Lights on the first Element and select all of the lights in the scene.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_2.png)

Then set Tag to lights. Therefore, our cleaned up and complete EventDispatcher code looks like the following:

```csharp
using UnityEngine;
using System.Collections;
using System;

public delegate void ProperEventHandler(object sender, EventArgs e);
public class EventArgs<T> : EventArgs
{
    public EventArgs(T v)
    {
        Value = v;
    }
    public T Value;
}
public class EventDispatcher : MonoBehaviour {
    public event ProperEventHandler ProperEvent;
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        GameObject[] Lights = GameObject.FindGameObjectsWithTag("Lights") as GameObject[];
        foreach(GameObject l in Lights)
        {
            Vector3 targetVector = l.transform.position - transform.position ;
            float distanceToTarget = targetVector.magnitude;
            EventListener el = l.GetComponent<EventListener>();
            if(distanceToTarget < 10 && el.isClose)
            {
                ProperEvent(gameObject.transform, new EventArgs<float>(distanceToTarget));
                el.isClose = true;
            }
            if(distanceToTarget > 10 && el.isClose)
            {
                ProperEvent(gameObject.transform, new EventArgs<float>(distanceToTarget));
                el.isClose = false;
            }
        }
    }
}
```

Therefore, we need to make a reference to EventListener in the script to determine whether or not we're close to the particular object or not. Then we send gameObject.transform as the sender.

And now the cleaned up EventListener code looks like this:

```csharp
using UnityEngine;
using System.Collections;
using System;
public class EventListener : MonoBehaviour
{
    public bool isClose;
    //Use this for initialization
    void Start ()
    {
        EventDispatcher dispatcher =
            GameObject.Find ("Main Camera").GetComponent<EventDispatcher> ();
        dispatcher.ProperEvent += ProximityEvent;
    }
    public void ProximityEvent (object sender, EventArgs e)
    {
        Transform t = sender as Transform;
        Vector3 targetVector = t.position - transform.position ;
        float distanceToTarget = targetVector.magnitude;
        if (distanceToTarget > 10)
        {
            gameObject.GetComponent<Light> ().intensity = 0.1f;
        }
        else
        {
            gameObject.GetComponent<Light> ().intensity = 2.0f;
        }
        Debug.Log (distanceToTarget);
    }
}
```

We're not making use of the `EventArgs<T>` in this situation. We could send any value to the `EventArgs` parameter, for instance, the number of hit points, ammo, or number of brains we've eaten. Any particular information that isn't already present on the `gameObject` can be added to the `EventArgs`.

## 7.15.6 What We've Learned

It's important to use events in an intuitive manner. In any situation in which a frame-by-frame update isn't required, an event should be implemented instead. Thanks to inheritance, we can make the following script and attach it to any one of the lights.

```csharp
using UnityEngine;
using System.Collections;
using System;

public class ColorChanger : EventListener {
    public Color CloseColor;
    public Color FarColor;

    public override void ProximityEvent (object sender, EventArgs e)
    {
        Transform t = sender as Transform;
        Vector3 targetVector = t.position - transform.position ;
        float distanceToTarget = targetVector.magnitude;
        if (distanceToTarget > 10)
        {
            gameObject.GetComponent<Light> ().color = CloseColor;
        }
        else
        {
            gameObject.GetComponent<Light> ().color = FarColor;
        }
        Debug.Log (distanceToTarget);
    }
}
