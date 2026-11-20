# 7.17.2. Clearing Events or Delegates

One important function the destructor does have a purpose for when being cleared is to clear an event or a delegate. With a simple delegate and event dispatcher we'll add in a couple of Debug.Log functions to announce when the dispatcher class is created and destroyed.

```
class EventDispatcher
{
    public EventDispatcher()
    {
        Debug.Log("Hello! from dispatcher");
    }

    public delegate void SomeDelegate();
    public event SomeDelegate SomeEvent;
    public void CallSomeEvent()
    {
        SomeEvent?.Invoke();
    }

    ~EventDispatcher()
    {
        Debug.Log("Goodbye from dispatcher");
    }
}
```

Then to make use of the function, we'll create a class which accepts the dispatcher as an argument in its constructor.

```
class SelfCleaning
{
    public int CountDown = 3;
    private EventDispatcher Dispatcher;
    public SelfCleaning(EventDispatcher dispatcher)
    {
        Dispatcher = dispatcher;
        Dispatcher.SomeEvent += OnSomeEvent;
        Debug.Log("Hello!, connecting to dispatcher");
    }

    public void OnSomeEvent()
    {
        Debug.Log("I should be destroyed in " + CountDown--);
    }

    ~SelfCleaning()
    {
        Dispatcher.SomeEvent -= OnSomeEvent;
        Debug.Log("Goodbye!, cleaning up dispatcher");
    }
}
```