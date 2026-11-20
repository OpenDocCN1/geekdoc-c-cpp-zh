```
void Start ()
{
    baseClasses = new BaseClass[10];
    for (int i = 0; i < 10 ; i ++)
    {
        BaseClass bc = new BaseClass(i.ToString());
        baseClasses[i] = bc;
    }
}
```

This will create a number of BaseClass objects and add them to an array. These objects can also be done with an ArrayList and using GameObject.FindObjectsOfType(typeof(object)); to get everything in the scene. After that, we would be able to sift through all of the objects, including all C# classes, and look for MyAttribute.

Next in the SpecialAttributes.cs class, we'll implement an Update () function as well as an event to get updated in the Update () loop.

```
public delegate void UpdateHandler();
public event UpdateHandler UpdateEvent;
void Update ()
{
    if(UpdateEvent != null)
    {
        UpdateEvent();
    }
}
```

This will create a handler and an event which is called inside of the Update () function called on each frame, thanks to MonoBehaviour. The BaseClass cannot do this on its own as it's not a child of MonoBehaviour. For this reason, we'll be using a UpdateEvent to call any function with the MyAttribute("Update") assigned.

Now the tricky part begins. We need to look at the class, find all the functions in the classes, get the attributes of those functions, and then add the function to the UpdateEvent. First we'll start with getting each object.

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
}
```

The above code does two things: It looks into our array of found objects and then gets the type of the object with Type t = o.GetType(), so we can get the methods from t with the GetMethods() reflection function. This turns into a MethodInfo[] array. Once we have this array, we can sort through each one and look for attributes.

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
    foreach(MethodInfo method in methods)
    {
        object[] attributes = method.GetCustomAttributes(true);
    }
}
```

To continue we'll look at the object's custom attributes assigned to the object[] attributes variable. So foreach method in method is how we'll look through the array MethodInfo[] obtained from