
To make this work, you'll want to change the ProximityEvent declaration to `public virtual void ProximityEvent(object sender, EventArgs e)`. A virtual function can be overridden to change the light's color rather than intensity.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_566_0.png)

Adding a second script makes this light change both in intensity and color. We don't want to include a `Start()` or `Update()` function in the ColorChanger class either. We'll allow the base class to take care of the functionality that adds the ProximityEvent to the EventDispatcher.

When setting up weapons, events are a simple easy way to manage what happens when the trigger is pulled. When the weapon is equipped, you add any weapon's class functions that need to execute to an event handler that activates when the weapon is used.

Collision events and hit events are also great places to call functions. One last thing is the following code.

```
void OnDestroy()
{
    EventDispatcher dispatcher =
        GameObject.Find("Main Camera").GetComponent<EventDispatcher>();
    dispatcher.ProximityEvent -= ProximityEvent;
}
```

To clean up after an object is destroyed, you'll want to take the function out of the EventHandler. You use -= ProximityEvent to pull the function back out of the EventDispatcher's event handler. This is very important; otherwise when the event is called, there will be a NullReferenceException error where the function's object used to be in the event handler.

If you write a similar proximity function in a Zombie class, you could use the same event handler that operates calling the lights. However, reusing the same event handler for every situation isn't the best practice. Organizationally, it's better to create a different handler for each situation. Because you can use different event handlers, you can also name each handler based on what it's used for.

A ZombieProximityEvent should handle distances to zombies, a LightProximityEvent should handle only lights, and so forth. The brevity of the code allows for more complex behaviors to take up fewer lines of code. In this sense, it’s more important to keep the lines of code as readable as possible.

## 7.16 Unity-Friendly Classes

When writing new classes, a classic programmer’s mentality would be to write a single monolithic class that handles many different tasks in a single complex algorithm. As a programmer, you might approach many different problems with a single complex solution. The better, more Unity-friendly approach is quite the opposite.

When we think about building a solution for a complex problem, it’s sometimes easier to start with a generalized solution. For instance, should we want to build a complex behavior for managing a group of zombies and humans chasing and eating one another, the first thought might be to write a crowd manager class that keeps track of each zombie and human, and then moves each one around based on a set of parameters.

This approach leads to what might be a single solution since we know everything about everyone in a scene. Writing this might be a difficult task, but getting it right would be quite an accomplishment; unfortunately, there are a few drawbacks. First off, now you have a single complex algorithm to debug, should small problems arise.

Next you run into an inflexibility problem. Rewriting anything to gain different behaviors turns into adding additional layers of complexity. Additional layers in an already complex class easily introduces more bugs and makes fixing those bugs more and more difficult.

The worst part of the monolithic approach comes when someone else needs to open your class and interpret what’s going on. The more complex your code is, the more difficult it is to explain. What makes things worse, the longer your algorithm, the more the explanation that is required. Usually nobody likes to read every little comment, even if you wrote detailed comments throughout your code.

### 7.16.1 Extensions

When we’re working with the built-in Unity 3D types such as GameObject, we’re unable to extend those classes. If we try to use the following code, we’ll get an interesting error:

```csharp
public class MyGameObject : GameObject
{
}
```

This produces the following output:

```
Assets/Example.cs(29,14): error CS0509: 'MyGameObject': cannot derive from
sealed type 'UnityEngine.GameObject'.
```

A sealed class means that it’s final, and no one else is allowed to extend or make further modifications to the GameObject class. However, it doesn’t mean that we can’t give the GameObject new functions. For instance, if we wanted gameObject.NewTrick();, we’re able to do this through Extensions methods.

### 7.16.2 A Basic Example

Let’s start with the Extensions project in which we have a simple Example.cs class with a namespace added at the bottom.

```csharp
using UnityEngine;
using System.Collections;
using Tricks;
public class Extensions : MonoBehaviour {
    //Use this for initialization
    void Start () {
```

```
}
//Update is called once per frame
void Update () {
}
namespace Tricks
{
using UnityEngine;
using System.Collections;
}
```

At the top we add using Tricks; to allow the Extensions class to use the contents of the namespace tacked on to the bottom of this class. In a more regular case, you should put the namespace into another file, but for clarity we're just going to merge these two objects together in this file.

```csharp
namespace Tricks
{
using UnityEngine;
using System.Collections;

public static class GameObjectExtensions
{
}
}
```

Here we use GameObjectExtensions, but this could be anything. So long as the name is descriptive as to what it's going to be doing, GameObjectExtensions is a good place to start. Inside of this class, we'll be adding our various functions that extend the GameObject class.

```
public static class GameObjectExtensions
{
public static void NewTrick(this GameObject go)
{
Debug.Log(go.name);
}
}
```

The public static void NewTrick() is our extension function. To extend the GameObject, we use the argument this GameObject go where the this keyword informs C# that we're writing an extension method. In the argument list, we use the identifier go that appears in the function as go.name. This NewTrick() simply prints the name of the gameObject to the Console.

```
public class Extensions : MonoBehaviour
{
// Use this for initialization
void Start ()
{

```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_568_0.png)

```
}
public void ...
// Update ...
void Update ()
{
if ( ...
{
UpdateEvent();
}
}
}
```

Back in the `Start()` function, if we write in `gameObject.N`, we get the above pop-up where we are shown `(Extension) void NewTrick()` in the list of functions available to the `gameObject` type. Perhaps our `NewTrick()` is not the most exciting trick for `gameObject` to have, but it is a good beginning. Selecting the `NewTrick()`; and running the game prints `Main Camera` to the console.

Any additional arguments must come after the argument where the keyword `this` is used. Depending on the type that follows this in the first argument, you can change the function to extend a different sealed class.

```csharp
public static void NewTrick(this GameObject go, Vector3 pos)
{
    go.transform.position = pos;
    Debug.Log(go.name);
}
```

Making the above addition of `Vector3 pos` and then using `go.transform.position = pos;` will tell the `gameObject` to update its position. Therefore, in the `Start()` function, we can use the following code to move the camera to `Vector3(1, 1, 1)`; when the `NewTrick(Vector3.one);` is used:

```csharp
void Start ()
{
    gameObject.NewTrick(Vector3.one);
}
```

The extension functions can be applied to any sealed class. When working with third-party libraries, it's often useful to add your own functions to classes which you don't have source code for.

The `static` keyword is necessary to make the function appear in any context. The same goes for the class in which the Extension function appears. The `static` class in which the function is written in is a side effect of a function not being able live on its own. A function is always a member of a class, even though it might not be related to the class in which it's written in.

An extension function can technically be written into any static class, though it would be confusing if they appeared in an unrelated class. Clear naming practices are just as important as ever, in particular when naming functions unrelated to the class they exist in.

As a consequence of extensions, it's easy to keep adding to a sealed class. Often if you're able to do, it's far better to add the functions to the class itself. This sidesteps the necessity of writing any number of extension functions. This doesn't just have to work on a `gameObject`.

```csharp
public static class GameObjectExtensions
{
    public static void NewTrick(this GameObject go, Vector3 pos)
    {
        go.transform.position = pos;
        Debug.Log(go.name);
    }

    public static void Zero(this Transform t)
    {
        t.position = Vector3.zero;
    }
}
```

In the above example, we can use `gameObject.transform.Zero();` to move the camera or any other object in the scene that has a transform to the center of the scene. However, this does highlight the fact that `Zero()` should probably appear in a different class called `TransformExtensions`, or should it?

Functions can be overloaded, so we can have more than one `Zero()` extension function in the class.

```csharp
public static class GameObjectExtensions
{
```
