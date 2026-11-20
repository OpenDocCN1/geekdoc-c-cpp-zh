This attribute is named UpdateAttribute and it's got a Delay float value. In a simple class we can use this to tag functions for updating with a frequency.

```
class HasUpdates
{
    // updates every half a second
    [Update(0.5f)]
    public void RequiresUpdateOften()
    {
        Debug.Log("Got Updated");
    }
    // updates every three seconds
    [Update(3f)]
    public void AlsoRequiresUpdateSlowly()
    {
        Debug.Log("Also Got Updated");
    }

    // doesn't get updated.
    public void DontUpdate()
    {
        Debug.Log("Exclude me.");
    }
}
```

A simple class named HasUpdates contains two tagged functions and one that's not tagged. The first has a frequency of 0.5f or an update every half a second. The second function has Update(3f), which means to update every three seconds. To serve as a starting point we simply print out either Got Updated or Also Got Updated when the functions are actually called.

```
// this class has methods
// that need updating.
HasUpdates needsUpdates = new HasUpdates();

// now we know what method has the attribute
// in the class type
var updateMethods = from m in needsUpdates.GetType().GetMethods()
                    where m.GetCustomAttributes<UpdateAttribute>() is UpdateAttribute
                    select m;
```

To start we'll make an instance of the class. The instance could occur anywhere as long as we can find the variable referencing the object. After that, we need a list of methods based on the object type. This contains the method names and if the method has the UpdateAttribute then we'll add it to the updateMethods from the Linq statement.