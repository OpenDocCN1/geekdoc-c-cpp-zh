This code fragment has two versions of the public MyClass() constructor. The second one takes in an int parameter and then converts it to a string before assigning it to the private string name. This allows us to use the following code to create a new class instance.

```
```csharp
void Start ()
{
    MyClass mc = new MyClass(3);
}
```
```

If we create a class with this code and use a number for its name, it’ll get assigned a 3 to its name as a character, not an int. Putting this into practice, we can create some more interesting constructors.

# ## 7.10.2 When to Create a New Class

Now that we’ve been working with classes for a few chapters, you might begin to wonder how often you’ll need to write a new class. To be honest, it’s something that you might end up doing more often than not. Nesting classes within a class is often helpful to organize and control data within a larger class that needs to manage several things at once.

For instance, we might look at creating an endless treadmill for a scrolling shooter. We could begin this task with a treadmill manager, something that would create, move, and destroy elements that need to scroll by. Each object that it creates should manage its own positioning within the treadmill’s parameters.

```
```csharp
using UnityEngine;
using System.Collections;

public class TreadmillManager : MonoBehaviour {
    //Use this for initialization
    void Start () {
    }

    //Update is called once per frame
    void Update () {
    }
}
```
```

Since there’s going to be many objects scrolling by, we’ll want an array. Some of the objects might move and fly around; others might be static objects that the player might collide with. Should we have two different nested classes? Or perhaps should we create two new classes?

Actually, we’re getting ahead of ourselves. We should focus on one thing at a time. After our class is created, we only need to move it to a new file, once it has grown beyond a reasonable number of functions and fields. Let’s start with at the beginning and think our way through. Let’s build the start of an Obstacle class for our TreadmillManager to work with.

```
```csharp
using UnityEngine;
using System.Collections;

public class TreadmillManager : MonoBehaviour
{
    class Obstacle
    {
        GameObject obstacle;
    }
    private Obstacle[] obstacles;
    public int ObstacleCount = 10;
    //Use this for initialization
    void Start ()
    {
        obstacles = new Obstacle[ObstacleCount];
        //creates a new array of the size requested
        for (int i = 0; i < ObstacleCount; i++)
```
```