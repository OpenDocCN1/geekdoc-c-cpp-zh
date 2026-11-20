
We're accessing all of the array, not just a single item in it, so we don't need to use something like foreach(GameObject g in boxes[0]) which would infer that at index 0 of boxes, there's an array for us to iterate through. Though arrays of arrays are possible, it's not our goal here. Iterating through arrays with the foreach doesn't give us the benefit of a counter like in the for loop, so we need to do the same thing as if we were using a while loop or a heavily rearranged for loop by setting up a counter ahead of time.

```
//Update is called once per frame
void Update ()
{
    int i = 0;
    foreach (GameObject go in boxes)
    {
        go.transform.position = new Vector3(1.0f, 0, 0);
        i++;
        print(i);
    }
}
```

Let's check our Console panel in the editor to make sure that this is working. It looks like the loop is repeating like one would expect. At the beginning of the Update () function, int i is set to 0; then while the foreach loop is iterating, it's incrementing the value up by 1 until each item in boxes has been iterated through.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_321_0.png)

Put the i to some use within the foreach loop statement by multiplying the x of the vector by i * 1.0f to move each cube to a different x location. Note that multiplying any number against 1 isn't all that interesting, but this is just a simple part of this demonstration. Again, check in the editor to make sure that each cube is getting put in a different x location by running the game.

```
//Update is called once per frame
void Update ()
{
    int i = 0;
    foreach (GameObject go in boxes)
    {
        go.transform.position = new Vector3(i * 1.0f, 0, 0);
        i++;
        print(i);
    }
}
```

So far everything should be working pretty well. You can change the offset by changing the value that the i is being multiplied by. Or, better yet, we should create a public variable to multiply the i variable by.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_322_0.png)

If you create a new public float spacing in the class scope, you can use it in your foreach loop.

```
go.transform.position = new Vector3(i * spacing, 0, 0);
```

By adding this here, you can now edit spacing and watch the cubes spread apart in real time. This is starting to get more interesting! Next let's play with some math, or more specifically Mathf.

## 6.5.1.2 Mathf

Mathf is a class filled with specific math functions, which we'll need to use fairly often. Mathf contains many functions such as abs for absolute value, and Sin and Cos for sine and cosine. To start with, we're going to create a float called wave and we'll assign to that Mathf.Sin(); which produces a sine wave when we put it in place of y in the Vector3.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_322_1.png)

To make this animated, we can use another useful trick from the Time class. Let's take a moment to thank all the busy programmers who know how to implement the math functions we're using here. There's more to these functions than just knowing the mathematics behind the simple concept of something like Sin. There's also a great deal of optimization that went into making the function work. This sort of optimization comes only from years of computer science experience and lots of know-how and practice. All of the mechanics behind this stuff is far beyond the scope of this book, so we'll just take advantage of their knowledge by using Mathf.

```
float wave = Mathf.Sin(Time.fixedTime + i);
go.transform.position = new Vector3(i * spacing, wave, 0);
```

## 6.5.1.3 Time

Time.fixedTime is a clock that starts running at the beginning of the game. All it's doing is counting up. Check what it's doing by printing it out using print(Time.fixedTime); and you'll just see a timer counting seconds. The seconds will be the same for all of the cubes, but by adding int i to each cube's version of wave, each one will have a different value for the wave.

We could have had a public float of 1.0 and incremented this with a small value, 0.01, for instance. This will have a similar effect to Time.fixedTime. The difference here is that fixedTime is tied to the computer's clock. Any slowdowns or frame rate issues will result in your Sin function slowing down as well.

What you should have is a slowly undulating row of cubes. This is also a pretty cool example of some basic math principles in action. We could continue to add more and more behaviors to each cube in the array using this method of extending the foreach statement, but this will only get us so far.

Once we want each cube to have its own individual sets of logic to control itself, it's time to start a new class. With the new class, it's important that we can communicate with it properly. Eventually, these other cubes will end up being zombies attacking the player, so we're on the right track.

## 6.5.2 Instantiating with AddComponent();

Create a new C# script in the Project panel and name it Monster. We're going to create a basic movement behavior using this new script. We're adding this new script to the cube primitive we were making before, but this time the script will be instantiated along with the cube.

It's important to understand that AddComponent() is a function specific to Unity 3D's GameObject class. The GameObject is a class written to handle everything related to how Unity 3D manages characters, items, and environments in a scene. Should you leave this comfortable game development tool and move on to some other application development, you will have to most likely use a different function to perform a similar task.

When you have a GameObject selected in the game editor, you have an option to add component near the bottom of the Inspector panel. We used this to add the Example script to our first cube. This should lead you to thinking that you can also add component with code. Looking into GameObject, you can find an AddComponent() function with a few different options.

```
//Example.cs
void Start ()
{
    boxes = new GameObject[numBoxes];
    for (int i = 0; i < numBoxes; i++)
    {
        GameObject box =
        GameObject.CreatePrimitive (PrimitiveType.Cube);
        box.AddComponent ("Monster"); //add component here!
        boxes [i] = box;
    }
}
```

In MonoDevelop, you can enter box.AddComponent("Monster"); to tell the box to add in the script of the same name. To prove that the script is behaving correctly, add in a print function to the Start () function of the Monster.cs file.

```
using UnityEngine;
using System.Collections;
public class Monster : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
        print ("I'm alive");
    }
}
```

When the game starts, the Example.cs will create a bunch of new instances of the Monster.cs attached to each cube. When the script is instantiated, it executes the Start () function. The Console should reflect the fact that the Start () function was called when the script was instantiated.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_324_0.png)

This reduces the amount of work a single script needs to do. Each object should manage its own movement. To do this, each object will need its own script. In the Monster.cs file, we need to replicate some of the variables that we created in the Example.cs file.

```
using UnityEngine;
using System.Collections;
public class Monster : MonoBehaviour
{
	public int ID;
}
```

Remember that we need to make these public, otherwise another script cannot find them. MonoDevelop is already aware of these variables.

After the box is created, we need to add in the “Monster” class to it. However, that’s just half of the task necessary to get our script up and running. We added an ID and a spacing value to Monster.cs, but we have yet to initialize them. We need to get a connection to the component we just added to the box object. To do this, we need to use GetComponent(), but there’s a bit more than just that.

## 6.5.3 Type Casting Unity 3D Objects

GetComponent() returns a component type, but it’s unaware of the specific type we’re looking for. We use some type casting to convert one type to another. Remember from before, we can turn an int 1 to a float 1.0f through type casting.

When type casting between objects or reference types, things get more trickier. A component is about as general as Unity 3D will get. However, we want a type Monster when we get that component back. Therefore, we need to say “I want this component from the box as a type monster.” To do this, C# has the `as` keyword for some basic type casting.

```
void Start ()
{
	boxes = new GameObject[numBoxes];
	for (int i = 0; i < numBoxes; i++)
	{
		GameObject box = 
			GameObject.CreatePrimitive(PrimitiveType.Cube);
		box.AddComponent("Monster");
		Monster m = box.GetComponent("Monster") as Monster;
		boxes [i] = box;
	}
}
```

After adding the component, we need to get access to it. Therefore, we create a Monster variable named m. Then we use the GameObject.GetComponent(); function to get an object called “Monster,” and we ask that we get it as a type Monster by adding as Monster after we ask for it.
