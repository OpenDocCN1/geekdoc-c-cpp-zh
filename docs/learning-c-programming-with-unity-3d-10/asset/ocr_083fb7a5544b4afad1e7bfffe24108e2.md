```
someFunction(out firstInt, out secondint);
print(firstInt + " " + secondint);
}
```

As we've seen, there are plenty of options when we begin to get familiar with how C# works. It's important to not let all of the options confuse us. At the same time, it's good to know how to do a single task in different ways, should you find one more convenient than another.

In addition ref also allows you to use the variable within the function. This means ref has both incoming and outgoing availability.

In the end, though, it's up to you to decide how to write and use functions and how they change values. How you decide to do this allows you to express your own ideas and methods through code. Different programming languages have different levels of expressiveness or expressivity. Basically, some languages are more strict, while others allow for more than one way to carry out any given task.

The expressivity of C# is fairly high, allowing you to try out many different methods to do the same thing. There are more C# practices, but by no means should you feel limited to a commonly used syntax. If you feel that a less commonly used syntax is more helpful, by all means use it.

# 6.20 Type Casting Numbers

We need to know more about a variety of different data types and how they're used before we can begin to understand how and why type casting is important. At this point, we need more casting from one type of data into another. Now that we've had a chance to use a wide variety of different data types, it's time we started learning why converting from one type to another is necessary.

We casted from object to float, but why is this required? C# is a type-safe programming language. What this means is that your code is checked for mixed types before it's compiled into machine-readable code. This is done to prevent any errors that show up while the code is running. When converting between types that are similar, we don't usually see too many errors. In the following code sample, we demonstrate why we don't want to use an integer for setting an object's position.

```
using UnityEngine;
using System.Collections;
public class TypeConversion : MonoBehaviour
{
    public int Zmove;
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        transform.position = new Vector3(0, 0, Zint);
    }
}
```

The result of this is a cube that snaps from one location to another. Assign a script named TypeConversion.cs to a cube in a new scene. Start the game and then use the Scene editor to observe the cube's movement when the Zmove is modified. The cube hops from point to point. Integers can't hold fractions. However, there are other types that do. The float type is a number type that stores the position of a decimal point.

Simply put, an integer is a whole number such as 1, 2, and 3. A fraction can have a value between 1 and 2, for example, 1.5625. Therefore, if we change from an int to a float, we'll get a