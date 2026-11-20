When we call the event dispatcher's event we send the listeners events until they are ready to destroy themselves.

```
class DestroyEventDispatcher
{
    public delegate void UpdateListeners();
    public event UpdateListeners UpdateListenerEvent;

    public void CallUpdateListenerEvent()
    {
        int count = 0;
        while(count++ < 5)
        {
            UpdateListenerEvent?.Invoke();
        }
    }
}
```

The class that sends the MonoBehaviour holds, calls the event a few times to make the MonoBehaviour decrement the CountDown value.

```
// cube primitive is created.
GameObject gameCube = GameObject.CreatePrimitive(PrimitiveType.Cube);
// the MonoBehaviour that scales the cube when the event is called
// then destroys itself once countdown is less than 0
UsesOnDestroy monoDestroyer = gameCube.AddComponent<UsesOnDestroy>();

// dispatcher will call the event that the self destroying MonoBehaviour
// is listening to.
DestroyEventDispatcher destroyDispatcher = new DestroyEventDispatcher();
// the event dispatcher is assigned to the MonoBehaviour
monoDestroyer.AssignListenerUpdater(destroyDispatcher);

// there will be a cube for a moment after start
// but it's destroyed almost right away.
destroyDispatcher.CallUpdateListenerEvent();
```

A cube primitive is created and the MonoBehaviour attached to the cube gameObject. Following the creation of the class, an event dispatcher is created. The MonoBehaviour derived class gets the assignment to the dispatcher where it assigns the event listener to the dispatcher's event.
We call the dispatcher's event which then raises the event enough times to trigger the UsesOnDestroy self destruction call Destroy(this). The final product is a scene with a cube of scale of -1 on the x, y, and z axis without any scripts attached to it. The only evidence that there was a script attached is the scale and the “OnDestroy Called.” printed to the Console.

# 7.17.4 The Ugly Truth

The unfortunate, or maybe fortunate truth to how garbage collection really works is a bit murky.