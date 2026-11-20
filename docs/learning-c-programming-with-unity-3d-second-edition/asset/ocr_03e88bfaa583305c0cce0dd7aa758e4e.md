```
class DestroyMe : MonoBehaviour
{
    private void OnDestroy()
    {
        Debug.Log("I've been destroyed.");
    }
}

void DestroyDestroyMe()
{
    DestroyMe destroyme = gameObject.AddComponent<DestroyMe>();
    Destroy(destroyme);
}
```

As soon as the MonoBehaviour is destroyed the OnDestroy() function is called and "I've been destroyed." is printed to the Console. With a similar setup as before, we store a variable for the event dispatcher. Instead of a constructor assigning the dispatcher's event to a function, we use a separate function where we assign the event dispatcher.

```
class UsesOnDestroy : MonoBehaviour
{
    DestroyEventDispatcher Dispatcher;
    private int CountDown = 3;
    public void AssignListenerUpdater(DestroyEventDispatcher dispatcher)
    {
        Dispatcher = dispatcher;
        Dispatcher.UpdateListenerEvent += OnupdateListener;
    }

    public void OnupdateListener()
    {
        Debug.Log("Got Updated");
        gameObject.transform.localScale = Vector3.one * CountDown;
        if (CountDown-- < 0)
        {
            Debug.Log("CountDown less than 0");
            Destroy(this);
        }
    }

    // One of the built-in MonoBehaviour functions
    private void OnDestroy()
    {
        Debug.Log("OnDestroy Called.");
        // similar to ~Destroy() function.
        Dispatcher.UpdateListenerEvent -= OnupdateListener;
    }
}
```