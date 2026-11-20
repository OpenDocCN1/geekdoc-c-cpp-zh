```
class GetSetWithEvent
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            if (value <= 0)
            {
                privateInt = 0;
            }
            else
            {
                privateInt = value;
                if (IntSetEvent != null)
                {
                    IntSetEvent(privateInt);
                }
            }
        }
    }
    public delegate void SetIntEventHandler(int i);
    public event SetIntEventHandler IntSetEvent;
}
```

```
void UseGetSetWithEvent()
{
    GetSetWithEvent getset = new GetSetWithEvent();
    getset.IntSetEvent += OnIntSet;
    getset.publicInt = 7;
    getset.publicInt = -13;
}
```

```
void OnIntSet(int i)
{
    Debug.Log("OnIntSet Called: " + i);
}
```

The above code instances the new class and then adds the OnIntSet() function to the getset.IntSetEvent inside of the GetSetWithEvent class. Once the value is set on the following line, we get the following output from the Console:

![](bbox=[0.305, 0.775, 0.655, 0.855])

This is a very useful result of setting a value. Looking closer at how the event is raised brings us some ideas about what this event can be used for.