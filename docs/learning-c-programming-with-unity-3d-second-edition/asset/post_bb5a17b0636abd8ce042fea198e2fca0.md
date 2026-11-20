
![](img/c2d973d966e3bd0374c67db0671bafd0_323_0.png)

So far is this promising. We created an array called boxes with 10 items. Then we wrote a for loop that creates a box on every iteration and then adds that box into a numbered slot in the boxes array. This is working well. Arrays lend themselves very well for iterating through.

We need to match the variable type with the type that's inside the array. Because the array boxes[] is filled with type GameObject, we need to use GameObject on the left of the in keyword. To the right of the keyword is the array we're going to iterate through.

We're accessing all of the array, not just a single item in it, so we don't need to use something like foreach(GameObject g in boxes[0]) which would infer that at index 0 of boxes, there's an array for us to iterate through. Though arrays of arrays are possible, it's not our goal here.

Iterating through arrays with the foreach doesn't give us the benefit of a counter like in the for loop, so we need to do the same thing as if we were using a while loop or a heavily rearranged for loop by setting up a counter ahead of time.

Let's check our Console panel in the editor to make sure that this is working. It looks like the loop is repeating like one would expect. At the beginning of the Update() function, int i is set to 0; then while the foreach loop is iterating, it's incrementing the value up by 1 until each item in boxes has been iterated through.

![](img/c2d973d966e3bd0374c67db0671bafd0_323_1.png)

Put the i to some use within the foreach() loop statement by multiplying the x of the vector by i * 1.0f to move each cube to a different x location. Note that multiplying any number against 1 is not all that interesting, but this is just a simple part of this demonstration. Again, check in the editor to make sure that each cube is getting put in a different x location by running the game.

```
int i = 0;
foreach (GameObject go in SomeBoxes)
{
    go.transform.position = new Vector3(i * 1.0f, 0, 0);
    i++;
    Debug.Log("Box: " + i);
}
```

So far everything should be working well. You can change the offset by changing the value that the i is being multiplied by. Or, better yet, we should create a public variable to multiply the i variable by.

```
public float Spacing;
```

If you create a new public float spacing in the class scope, you can use it in your foreach loop.

```
go.transform.position = new Vector3(i * Spacing, 0, 0);
```

By adding this here, you can now edit spacing and watch the cubes spread apart in real time. This is starting to get more interesting! Next let’s play with some math, or more specifically Mathf.

### 6.5.1.2 Mathf

The Mathf class is filled with many commonly used math helpers. Mathf contains many functions such as abs for absolute value, and Sin and Cos for sine and cosine. To start with, we’re going to create a float called wave and we’ll assign that to Mathf.Sin(i); which produces a sine wave when we put wave in place of y in the Vector3.

![](img/c2d973d966e3bd0374c67db0671bafd0_324_0.png)

To make this animated, we can use another useful trick from the Time class. Let's take a moment to thank all the busy programmers who know how to implement the math functions we're using here. There's more to these functions than just knowing the mathematics behind the simple concept of something like Sin. There's also a great deal of optimization that went into making the function work. This sort of optimization comes only from years of computer science experience and lots of know-how and practice. The mechanics behind this stuff is far beyond the scope of this book, so we'll just take advantage of their knowledge by using Mathf.

```
int i = 0;
foreach (GameObject go in SomeBoxes)
{
    float wave = Mathf.Sin(Time.fixedTime + i);
    go.transform.position = new Vector3(i * Spacing, wave, 0);
    i++;
}
```

### 6.5.1.3 Time

Time.fixedTime is a clock that starts running at the beginning of the game. All it's doing is counting up. Check what it's doing by printing it out using Debug.Log(Time.fixedTime); and you'll just see a timer counting seconds. The seconds will be the same for all of the cubes, but by adding int i to each cube's version of wave, each one will have a different value for the wave.

We could have had a public double of 1.0 and incremented this with a small value, 0.01, for instance. This will have a similar effect to Time.fixedTime. The difference here is that fixedTime is tied to the computer's clock. Any slowdowns or frame rate issues will result in your Sin function slowing down as well.

What you should have is a slowly undulating row of cubes. This is also a pretty cool example of some basic math principles in action. We could continue to add more and more behaviors to each cube in the array using this method of extending the foreach statement, but this will only get us so far.

Once we want each cube to have its own individual sets of logic to control itself, it's time to start a new class. With the new class, it's important that we can communicate with it properly. Eventually, these other cubes will end up being zombies attacking the player, so we're on the right track.

## 6.5.2 Instancing with AddComponent();

The project contains a script named Monster which is added to the array using the AddComponent() function found in the GameObject class. The GameObject is a class written to handle everything related to how Unity 3D manages characters, items, and environments in a scene. Should you leave this comfortable game development tool and move on to some other application development, you will have to most likely use a different function to perform a similar task.

When you have a GameObject selected in the game editor, you have an option to add component near the bottom of the Inspector panel. We used this to add the ArraysRevised script to our first cube. This should lead you to thinking that you can also add component with code. Looking into GameObject, you can find an AddComponent() function with a few different options.

```
MonsterBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
    GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
    box.AddComponent(typeof(Monster));
    MonsterBoxes[i] = box;
}
```

You can use box.AddComponent(typeof(Monster)); to tell the box to add in the script of the same name. If there wasn't a Monster script you get an error but Visual Studio can fix the problem by generating a class.

![](img/c2d973d966e3bd0374c67db0671bafd0_326_0.png)

After generating a class add using UnityEngine and : MonoBehaviour; change internal to public and you've converted the generic class to a Unity 3D component for use in the scene.

```csharp
using UnityEngine;
public class Monster : MonoBehaviour
{
}
```

To prove that the script is behaving correctly, add in a print function to the Start() function of the Monster.cs file.

```csharp
void Start()
{
    Debug.Log("Im Alive!");
}
```

When the game starts, the ArraysRevisited.cs will create a bunch of new instances of the Monster.cs attached to each cube. When the script is instantiated, ArraysRevisited executes the Start() function. The Console should reflect the fact that the Start() function was called when the Monster script was instantiated.

![](img/c2d973d966e3bd0374c67db0671bafd0_327_0.png)

This reduces the amount of work a single script needs to do. Each object should manage its own movement. To do this, each object will need its own script. In the Monster.cs file, we need to replicate some of the variables that we created in the ArraysRevisited.cs file.

```
public int ID;
public float Spacing = 1.1f;
```

Remember that we need to make these public, otherwise another script cannot find them. MonoDevelop is already aware of these variables.

After the box is created, we need to add in the “Monster” class to it. However, that’s just half of the task necessary to get our script up and running. We added an ID and a spacing value to Monster.cs, but we have yet to initialize them. We need to get a connection to the component we just added to the box object. To do this, we need to use GetComponent(), but there’s a bit more than just that.

## 6.5.3 Type Casting Unity 3D Objects

GetComponent() returns a component type, but it’s unaware of the specific type we’re looking for. We use some type casting to convert one type to another. Remember from before, we can turn an int to a float 1.0f or through type casting.

When type casting between objects or reference types, things get tricky. A component is about as general as Unity 3D will get. However, we want a type Monster when we get that component back. Therefore, we need to say, “I want this component from the box as a type monster.” To do this, C# has the keyword as for some basic type casting.

```
MonsterBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
    GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
    box.AddComponent(typeof(Monster));
    Monster m = box.GetComponent(typeof(Monster)) as Monster;
    MonsterBoxes[i] = box;
}
```
